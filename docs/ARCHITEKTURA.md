# Architektura – jak to działa i jak jest połączone

Mapa plików i zasady: [`CLAUDE.md`](../CLAUDE.md). Tu: przepływy krok po kroku, model danych, współbieżność,
kody błędów, Docker. Nazwy w nawiasach to `plik:funkcja`, żeby od razu wiedzieć, gdzie szukać.

## 1. Komponenty

```
                        ┌──────────────────────────── GMod (addon 3D Stream Radio) ─────────────────────────────┐
                        │                                                                                        │
  gracz wkleja URL ──►  │  SERWER GMod                                   KLIENCI GMod (każdy, kto słyszy radio)  │
                        │  stream.lua:StartConnectingProcess             stream.lua:StartConnectingProcess       │
                        │   └ interface youtube/spotify.lua               └ interface youtube/spotify.lua        │
                        │      └ StreamRadioConverter (SRC)                  └ StreamRadioConverter (SRC)        │
                        │         X-SR-Key: <sekret>   ──── net: token ────►    X-SR-Token: <token gracza>      │
                        └───────────────┬──────────────────────────────────────────────┬─────────────────────┘
                                        │ POST /api/convert, /api/playlist,            │ POST /api/convert,
                                        │ /api/prefetch, /api/ranks                    │ /api/playlist
                                        ▼                                              ▼  GET /stream/<id>.mp3 (BASS)
                        ┌──────────────────────────── yt-converter (Go, Docker) ──────────────────────────────┐
                        │ server.go  →  auth.go (klucz/token, limity)  →  convert.go (doConvert)              │
                        │                                                  │                                  │
                        │   store.go (SQLite)  ◄───────────────────────────┤                                  │
                        │   spotify.go (Web API) ◄── Spotify → wyszukanie YT┤                                  │
                        │   ytdlp.go ── pula workerów ── yt-dlp + ffmpeg ──► cache/<id>.mp3 ──► stream.go     │
                        └─────────────────────────────────────────────────────────────────────────────────────┘
```

Najważniejsze: **każde** odtworzenie powoduje 1 żądanie z serwera GMod + po 1 żądaniu z każdego klienta, który
słyszy radio. Backend łączy je w jedną konwersję, a odpowiedzi dla reszty to tanie trafienia w cache.

## 2. Przepływ: pojedynczy utwór YouTube

### 2.1 Addon

1. Gracz ustawia URL → `stream.lua:CLASS:SetURL(url, ply)` zapamiętuje `self._triggerPly` (tylko serwer).
2. `stream.lua:StartConnectingProcess` buduje `context = { ply = … }` (gracz, który kliknął; inaczej właściciel
   encji przez `GetOwner`/`CPPIGetOwner`) i woła `StreamRadioLib.Interface.Convert(url, cb, context)`.
3. `interface.lua:LIB.Convert` wybiera interfejs po `CheckURL` (priorytety: Spotify −10001, YouTube −10000) i woła
   `RADIOIFACE:Convert(url, cb, context)`.
4. `youtube.lua:Convert` → `g_resolver:ConvertTrack(videoId, url, context, ERR, DebugLog, cb)`
   (`streamradio_converter.lua:NewResolver`):
   - cache wyniku w Lua: 300 s, klucz = id filmu + bazowy URL konwertera,
   - deduplikacja: drugie wywołanie dla tego samego id dopisuje się do `pending` (wpis traci ważność po 180 s),
   - `SRC.Post("/api/convert", SRC.BuildBody(url, context))`.
5. `SRC.Post` → `SRC.GetAuthHeaders`:
   - **serwer**: `X-SR-Key` = convar sekretu,
   - **klient**: `X-SR-Token`; gdy brak tokenu – prosi serwer (`NET_TOKEN_REQUEST`) i czeka do 10 s,
   - odpowiedź 401 u klienta → `InvalidateToken` + jedna ponowna próba.
6. Odpowiedź → `stream_url` doklejony do bazowego URL → callback interfejsu → `stream.lua`:
   - serwer: `ent:OnStreamConverted(...)`, potem błąd `MISSING_GM_BASS3` (serwer zwykle nie gra dźwięku – to normalne),
   - klient: BASS gra `http://konwerter:9999/stream/<id>.mp3`.

`SRC.BuildBody`: serwer wysyła `nick, steamid, rank, player_ip` gracza z kontekstu i `server_ip` (bez portu);
klient wysyła tylko `nick` (SteamID i ranga są w tokenie).

### 2.2 Backend (`convert.go:doConvert`)

Kolejność kroków (ważna – od taniego do drogiego):

1. walidacja URL (pusty / >2048 znaków) → `INVALID_URL`,
2. `store.IsBlocked(steamid)` (mapa w pamięci) → `BLOCKED`,
3. rozpoznanie źródła: `media.YouTubeVideoID`, inaczej `media.SpotifyTrackID` → Spotify (punkt 4),
4. **szybka ścieżka**: `converter.lookupCache` (wiersz w DB **i** plik na dysku) → sprawdzenie limitu długości →
   `converter.touch` (przesunięcie wygaśnięcia, max raz na 10 min) → `finish` (historia `cached=1`),
5. limit pracy `workLimiter` (`auth.go:workKey`: per SteamID, inaczej per IP / serwer) → `RATE_LIMITED`,
6. limit dzienny: `store.DailyConversions` + konwersje w toku tego gracza (`reserve/inflightFor`) → `DAILY_LIMIT`,
7. `converter.ensure(videoID, maxDur)`:
   - ponowne `lookupCache`,
   - jeśli ktoś już konwertuje ten film (`flights[videoID]`) → czeka na wynik; jeśli lider miał ostrzejszy limit
     długości, a my łagodniejszy – próbujemy sami,
   - inaczej zostaje liderem → `converter.run` → `ytdlp.Runner.Convert` w kontekście serwera (rozłączenie gracza
     nie przerywa konwersji innym) → `store.PutCache` → ewentualnie `enforceCacheSize`,
8. `finish` → historia (`cached=0` dla lidera, `1` dla czekających), metryki, odpowiedź JSON.

### 2.3 yt-dlp (`ytdlp.go:Runner.Convert`)

- wstępne odrzucenie z pamięci metadanych (`infoCache`, 1 h), jeśli długość/live już znane,
- kolejka: więcej niż `MAX_CONCURRENT_CONVERSIONS + MAX_QUEUED_CONVERSIONS` oczekujących → `ErrBusy` (`503 BUSY`),
- semafor `convSem` (`MAX_CONCURRENT_CONVERSIONS`), timeout `CONVERSION_TIMEOUT_SECONDS`,
- **jedno** wywołanie:
  `--print "pre_process:%(id)s\t%(duration)s\t%(is_live)s\t%(title)s" --no-simulate --break-match-filters "!is_live & duration <= N" -f AUDIO_FORMAT -x --audio-format mp3 --audio-quality Q -o cache/.tmp/<id>.%(ext)s`
  - `pre_process` drukuje metadane **przed** filtrem → znamy długość także przy odrzuceniu,
  - `--break-match-filters` daje kod 101 przy odrzuceniu (zwykłe `--match-filters` kończy się kodem 0 bez pliku),
- `run()`: każde wywołanie dostaje własną kopię cookies (`cache/.tmp/cookies-*.txt`), własną grupę procesów
  (timeout zabija też ffmpeg), stdout ≤ 8 MB, stderr ≤ 64 KB,
- sukces → `rename(cache/.tmp/<id>.mp3 → cache/<id>.mp3)`, sprzątanie `cache/.tmp/<id>.*` zawsze.

Wspólne argumenty (`baseArgs`): `--ignore-config --no-color --no-progress --socket-timeout 20 --cache-dir data/yt-dlp-cache --js-runtimes node [--impersonate chrome] [--cookies kopia]`.

Lookupy (`Info`, `Search`, `Playlist`) mają osobny semafor `MAX_CONCURRENT_META` i używają `--print` zamiast `--dump-json`.

## 3. Przepływ: Spotify

1. `spotify.lua` rozpoznaje `open.spotify.com/(intl-xx/)track/<22 znaki>` i `spotify:track:` (klucz cache = track id).
2. Backend `convert.go:resolveSpotify`:
   - tabela `spotify_cache` (trwałe mapowanie track → film YouTube) → od razu dalej jak YouTube,
   - inaczej (raz na utwór dzięki `singleflight`): `spotify.GetTrack` (cache 6 h) → `yt.Search("Artyści - Tytuł", 5)` →
     `pickBestMatch` (najbliższa długość do Spotify, lekka preferencja kolejności YouTube, pomija live) → `PutSpotify`,
   - pierwsze rozwiązanie liczy się do limitu pracy.
3. Dalej identycznie jak YouTube (`video_id` w odpowiedzi to film YouTube, dodatkowo `track_id`, `source: "spotify"`).

Token Spotify (`spotify.go:getToken`) jest odświeżany pod mutexem; 401 z API → jedno wymuszone odświeżenie.

## 4. Przepływ: playlisty

```
URL playlisty ──► interface:ConvertPlaylist
                    └ resolver:FetchPlaylist ── POST /api/playlist (z kontekstem gracza)
                         backend: cache 10 min + singleflight (yt.Playlist / spotify.PlaylistTracks)
                                  filterPlaylist (za długie dla rangi, [Deleted]/[Private]) → skipped
                                  start_index = pozycja filmu z watch?v=X&list=Y
                    └ TryAt(start): ConvertTrack(pozycja); błąd „utworowy” → następna (max 3 próby)
                    └ callback(true, streamUrl, nil, { tracks, currentIndex })   ← 5. argument
stream.lua (SERWER, przed sprawdzeniem BASS):
   ent:SetPlaylist(tracks, currentIndex) + tryb pętli PLAYLIST
   ent:OnStreamConverted(success, err, context)
       sukces → SRC.Prefetch(następna pozycja) ── POST /api/prefetch (tylko przy wolnym workerze, w tle)
       błąd utworu (FAILED/TOO_LONG/INVALID_URL/LIVE) → po 1 s PlayNextPlaylistItem
                                                       (stop po min(długość, 10) błędach z rzędu)
koniec utworu → sent_streamradio:StreamOnTrackEnd (upstream) → PlayNextPlaylistItem
             → PlayStreamInternal(url pozycji) → zwykły pojedynczy utwór (zwykle trafienie w cache dzięki prefetch)
```

- Klienci też wołają `/api/playlist` (potrzebują URL pierwszego utworu), ale `SetPlaylist` działa tylko na serwerze.
- Pozycje Spotify w playliście encji mają postać `https://open.spotify.com/track/<id>` (nie `spotify:`).
- Błędy „ogólne” (`UNAVAILABLE`, `RATE_LIMITED`, `BLOCKED`, `DAILY_LIMIT`) **nie** przeskakują – zatrzymują playlistę,
  bo kolejne utwory i tak by padły (`SRC._itemErrors`).
- `/api/prefetch` zapisuje historię tylko, jeśli naprawdę konwertował (liczy się do limitu dziennego gracza).

## 5. Uwierzytelnianie i tokeny

| kto | nagłówek | co backend ufa |
|---|---|---|
| serwer GMod | `X-SR-Key: API_SECRET` | `steamid`, `rank`, `server_ip`, `player_ip` z body |
| klient GMod | `X-SR-Token` | SteamID i ranga z tokenu; z body tylko `nick` |
| ktokolwiek | – | `/stream/*`, `/api/health` |

Endpointy tylko dla klucza serwera: `/api/history`, `/api/ranks`, `/api/prefetch` (`auth.go:serverOnly`).

Cykl życia tokenu (`streamradio_converter.lua`):

| zdarzenie | akcja |
|---|---|
| `PlayerInitialSpawn` (+1 s) | serwer wysyła token (`net "StreamRadio_ConverterToken"`: token + TTL) |
| zmiana grupy (`CAMI.PlayerUsergroupChanged`, `ULibUserGroupChanged`) | nowy token (nowa ranga) |
| co 30 min | nowe tokeny dla wszystkich |
| klient bez tokenu / po 401 | `net "StreamRadio_ConverterTokenReq"` (serwer: max 1 na 10 s na gracza) |
| ważność | 6 h (`exp` liczony zegarem serwera GMod); backend odrzuca `exp` w przeszłości i dalej niż `CLIENT_TOKEN_MAX_TTL_SECONDS` |

Boty i gracze bez poprawnego `STEAM_x:y:z` tokenu nie dostają. Ranga spoza `[A-Za-z0-9_-]{1,32}` → `user`.

Limitery (`auth.go`):
- `floodLimiter`: 240 żądań/min na IP dla wszystkiego poza kluczem serwera,
- `workLimiter`: `RATE_LIMIT_MAX` / okno per gracz (lub IP), `RATE_LIMIT_SERVER_MAX` dla serwera bez gracza –
  tylko dla nowych konwersji i lookupów,
- `loginLimiter`: 10 prób logowania do `/dev` na 15 min na IP.

## 6. Limity rang (`config.go:LimitsFor`)

| wpis w `data/rank-limits.json` | długość | dziennie |
|---|---|---|
| `"user": {"maxDurationSeconds": 600, "dailyConversions": 20}` | 600 s | 20 nowych konwersji / 24 h |
| `"vip": {"maxDurationSeconds": 0, ...}` | bez limitu | wg wpisu (0 = bez limitu) |
| `"admin": null` | bez limitu | bez limitu |
| ranga nieobecna w pliku | `MAX_DURATION_SECONDS` | bez limitu |

Ranga pochodzi z tokenu (klient) albo body (serwer); brak → `default`. Plik zapisywany atomowo (tmp + rename)
przez konsolę dev i od razu przeładowany w pamięci.

## 7. Kody błędów (backend → Lua → komunikat w grze)

ID błędów w grze: YouTube = 110000 + przesunięcie, Spotify = 120000 + przesunięcie (`SRC.RegisterErrors`).

| `code` (JSON) | HTTP | Lua `ERR.*` | +id | przeskok w playliście |
|---|---|---|---|---|
| (brak połączenia, brak URL/sekretu) | −1 | `UNAVAILABLE` | 0 | nie |
| `UNAUTHORIZED`, `SPOTIFY_DISABLED`, 401/403 | 401/400 | `UNAVAILABLE` | 0 | nie |
| `CONVERSION_FAILED`, `TIMEOUT`, `INFO_FAILED`, `PLAYLIST_FAILED`, `SPOTIFY_FAILED`, `BAD_REQUEST`, inne | 5xx/400 | `FAILED` | 1 | tak |
| `TOO_LONG` | 400 | `TOO_LONG` | 2 | tak |
| `INVALID_URL` | 400 | `INVALID_URL` | 3 | tak |
| `RATE_LIMITED`, `BUSY` | 429/503 | `RATE_LIMITED` | 4 | nie |
| `BLOCKED` | 403 | `BLOCKED` | 5 | nie |
| `DAILY_LIMIT` | 429 | `DAILY_LIMIT` | 6 | nie |
| `LIVE_UNSUPPORTED` | 400 | `LIVE` | 7 | tak |
| `NOT_FOUND` (`/stream`), `FORBIDDEN`, `INTERNAL` | 404/403/500 | – | – | – |

Dodając kod: `convert.go:doConvert` (sekcja `fail`) → `streamradio_converter.lua:SRC.MapError` → ta tabela.

## 8. Dane na dysku

```
data/                          (wolumen /app/data)
  history.db (+ -wal, -shm)    SQLite, WAL
  rank-limits.json             limity rang
  yt-dlp-cache/                cache yt-dlp (rozwiązania JS YouTube) – przyspiesza kolejne wywołania
cache/                         (wolumen /app/cache)
  <videoId>.mp3                gotowe pliki, serwowane przez /stream
  .tmp/                        pobieranie w toku + kopie cookies (czyszczone przy starcie)
cookies/cookies.txt            (wolumen :ro) cookies Netscape dla YouTube
```

Tabele (`store.go:migrate`, zgodne ze starą wersją Node):

| tabela | klucz | kolumny / uwagi |
|---|---|---|
| `history` | `id` | `video_id, title, duration, nick, steamid, server_ip, cached, source, rank, created_at`; indeksy `(created_at)`, `(video_id)`, `(steamid, created_at)`; deduplikacja: ten sam gracz + film w 60 s |
| `cache_entries` | `video_id` | `title, duration, file_path, file_size, created_at, expires_at, last_access`; wygaśnięcie przesuwane przy odtworzeniu |
| `spotify_cache` | `track_id` | `video_id, title, artist, duration` – trwałe mapowanie Spotify → YouTube |
| `blocked_players` | `steamid` | `reason, blocked_at`; kopia w pamięci (`Store.blocked`) sprawdzana przy każdym żądaniu |

## 9. Zadania w tle

| co | kiedy | gdzie |
|---|---|---|
| usuwanie wygasłych (partie po 500), sierot (plik bez wiersza > 10 min, wiersz bez pliku), LRU ponad `MAX_CACHE_SIZE_MB` | start + co 15 min | `stream.go:janitor`, `enforceCacheSize` |
| czyszczenie `cache/.tmp` (wszystko przy starcie, potem starsze niż 2× timeout) | jw. | `stream.go:sweepTmp` |
| przycinanie historii (`HISTORY_DAYS`) + `PRAGMA optimize` | raz na dobę | `janitorLoop` |
| GC limiterów / sesji dev | co 1 / 10 min | `auth.go:gcLoop`, `dev.go:gcLoop` |
| wykrycie wersji yt-dlp i celu `--impersonate` | start | `ytdlp.go:detect` |
| tokeny graczy, lista rang do `/api/ranks` | patrz §5 / co 5 min | addon |

## 10. Pamięci podręczne (cache) – zestawienie

| co | gdzie | czas |
|---|---|---|
| plik mp3 | dysk `cache/` | `CACHE_DAYS` od ostatniego odtworzenia |
| mapowanie Spotify → YouTube | SQLite | na zawsze |
| metadane filmu (`Info`) | pamięć `ytdlp.infoCache` | 1 h, 2048 wpisów |
| utwór Spotify (API) | pamięć `spotify.trackCache` | 6 h |
| playlista | pamięć `converter.playlists` | 10 min |
| wynik konwersji po stronie GMod | Lua `resolver.cache` | 5 min |

## 11. Docker

- **Budowanie** (`Dockerfile`): etap `golang:1.26-trixie` (binarka statyczna, `CGO_ENABLED=0`) → `mwader/static-ffmpeg`
  (ffmpeg/ffprobe) → `node:22-trixie-slim` (tylko binarka `node`) → runtime `debian:trixie-slim` + Python venv
  `/opt/yt` z `yt-dlp[default]==YTDLP_VERSION` i `curl_cffi`.
- **Start** (`docker-entrypoint.sh`, jako root): naprawa właściciela `/app/data`, `/app/cache` (uid 10001),
  opcjonalnie `pip install -U yt-dlp` (`YTDLP_AUTO_UPDATE=1`) → `setpriv` na użytkownika `app` → `tini` → `yt-converter`.
  `tini` musi działać jako `app`, inaczej (przy `cap_drop: ALL`) nie przekaże SIGTERM.
- **Compose**: porty `${HOST_PORT:-9999}:9999`, wolumeny `data`, `cache`, `cookies:ro`, `cap_drop: ALL` + minimalne
  `cap_add` dla entrypointu, `no-new-privileges`, rotacja logów 3×10 MB, `stop_grace_period: 30s`.
- **Zdrowie**: `HEALTHCHECK` → `yt-converter -healthcheck` → `GET /api/health` (503 gdy yt-dlp nie działa).
- **Zatrzymanie**: SIGTERM → `http.Server.Shutdown` (20 s) → anulowanie kontekstu (zabija konwersje) → zamknięcie bazy.

## 12. Konsola dev (`/dev`)

Włączana `DEV_CONSOLE=1` + `DEV_CONSOLE_TOKEN` (≥ 12 znaków). Logowanie formularzem → cookie `_dcs`
(`HttpOnly`, `SameSite=Strict`, `Path=/dev`, 8 h). Metody zmieniające stan sprawdzają nagłówek `Origin`.

| zakładka | API |
|---|---|
| statystyki | `GET /dev/api/stats` (system, liczniki, limity rang, znane rangi z `/api/ranks`) |
| zdarzenia | `GET /dev/api/events` (bufor 500 ostatnich) |
| gracze / blokady | `GET /dev/api/players`, `DELETE /dev/api/players/{steamid}`, `GET/POST /dev/api/blocked`, `DELETE /dev/api/blocked/{steamid}` |
| cache | `GET /dev/api/cache`, `DELETE /dev/api/cache[/{videoId}]` |
| limity rang | `GET/PUT /dev/api/rank-limits`, `DELETE /dev/api/rank-limits/{rank}` |
| test | `GET /dev/api/convert-test?url=` (SSE z logiem, ta sama ścieżka co API), `POST /dev/api/simulate` (wywołanie `doConvert` w procesie) |

W `dev.html` wartości wstawiane do `onclick="…"` muszą iść przez `jsArg()`, nie samo `esc()`.

## 13. Diagnostyka

| objaw | sprawdź |
|---|---|
| `docker compose logs` pokazuje `config … API_SECRET is empty or still a placeholder` | ustaw `API_SECRET` w `.env` |
| `/api/health` → `degraded` | yt-dlp nie startuje w kontenerze (`docker exec yt-converter yt-dlp --version`) |
| „Sign in to confirm you're not a bot” w logu | świeże `cookies/cookies.txt` |
| `JS runtimes: node-XX (unsupported)` | Node < 22 (ręczna instalacja poza Dockerem) |
| w GMod `[StreamRadio Converter] WARNING: HMAC self-test failed` | `util.SHA256` w tej wersji GMod nie obsługuje danych binarnych – tokeny klientów nie zadziałają |
| klienci: „Converter server is not configured or unreachable” | `sv_streamradio_converter_url` (replikowany), sieć do portu 9999, token (włącz `sv_streamradio_yt_debug 1`) |
| playlista staje | tryb pętli encji = playlist? błąd ogólny (rate limit/limit dzienny) zatrzymuje celowo |
| wysokie CPU | `MAX_CONCURRENT_CONVERSIONS`, `AUDIO_QUALITY` (ffmpeg/LAME to główny koszt) |

Debug: `LOG_LEVEL=debug` (backend), `sv_streamradio_yt_debug 1`, `sv_streamradio_spotify_debug 1` (addon, oba realmy).

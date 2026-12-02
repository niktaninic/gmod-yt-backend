# CLAUDE.md – mapa projektu

Skrót dla kolejnych sesji (i ludzi). Szczegółowe przepływy: [`docs/ARCHITEKTURA.md`](docs/ARCHITEKTURA.md).
Historia błędów i powody decyzji: [`docs/ANALIZA.md`](docs/ANALIZA.md). Instrukcja dla admina: [`README.md`](README.md).

## Co to jest

Backend konwertujący YouTube/Spotify → mp3 dla addonu GMod
[3D Stream Radio](https://github.com/Grocel/3D-Stream-Radio) + zmienione pliki tego addonu.

```
yt-converter-server/        backend Go (jedyny serwer, działa w Dockerze)
3d-stream-radio-master/lua/ TYLKO pliki zmienione/dodane względem upstream addonu
docs/                       ARCHITEKTURA.md (jak działa), ANALIZA.md (znalezione błędy)
```

Upstream addonu NIE jest w repo. Do porównań: `git clone --depth 1 https://github.com/Grocel/3d-stream-radio`
i `diff` z plikami z `3d-stream-radio-master/lua/`.

## Gdzie co jest – backend (`yt-converter-server/`)

| plik | odpowiada za |
|---|---|
| `cmd/server/main.go` | start, logowanie (slog), graceful shutdown, `-healthcheck` dla Dockera |
| `internal/config/config.go` | env + `.env`, walidacja (`API_SECRET` obowiązkowy), limity rang `LimitsFor()`, zapis `rank-limits.json` |
| `internal/media/ids.go` | parsowanie URL YouTube/Spotify, walidacja SteamID/IP |
| `internal/ytdlp/ytdlp.go` | uruchamianie yt-dlp: `Convert` (1 wywołanie: metadane+filtr+mp3), `Info`, `Search`, `Playlist`; semafory, kopia cookies, zabijanie grupy procesów |
| `internal/spotify/spotify.go` | Spotify Web API (token client-credentials, utwór, playlista) |
| `internal/store/store.go` | SQLite (modernc, bez CGO): historia, indeks cache, mapa spotify→youtube, blokady (blokady w pamięci) |
| `internal/server/server.go` | routing (`Handler()`), middleware log/recover, `clientIP`, `writeError` |
| `internal/server/auth.go` | `X-SR-Key` vs `X-SR-Token` (HMAC), `withAuth`, `serverOnly`, rate limitery |
| `internal/server/convert.go` | **rdzeń**: `doConvert`, `converter.ensure` (deduplikacja „flights”), Spotify→YT, `/api/info`, `/api/playlist`, `/api/prefetch` |
| `internal/server/stream.go` | `/stream/*.mp3` (`http.ServeContent`), `/api/health`, `/api/history`, `/api/ranks`, janitor cache |
| `internal/server/metrics.go` | liczniki, bufor zdarzeń, statystyki systemu dla konsoli dev |
| `internal/server/dev.go` + `web/dev.html` | konsola `/dev` (sesje, API, test SSE, symulator) – HTML osadzony przez `go:embed` |
| `testdata/fake-ytdlp` | atrapa yt-dlp do testów bez YouTube |

## Gdzie co jest – addon (`3d-stream-radio-master/lua/`)

| plik | odpowiada za |
|---|---|
| `autorun/streamradio_converter.lua` | **wspólny moduł `StreamRadioConverter` (SRC)**: convary, HMAC, tokeny klientów (net), `SRC.Post`, resolver z cache, mapowanie błędów, `SRC.Prefetch`, rejestracja kodów błędów |
| `streamradio_core/interfaces/youtube.lua` | interfejs „YouTube” (rozpoznanie URL, playlisty) – cienki, używa SRC |
| `streamradio_core/interfaces/spotify.lua` | interfejs „Spotify” – jw. |
| `streamradio_core/interfaces/file.lua` | nie łapie `spotify:` URI (inaczej przejąłby je interfejs plików) |
| `streamradio_core/interface.lua` | przekazuje `context` (gracz) i `playlistData` (5. argument callbacku) |
| `streamradio_core/classes/stream.lua` | `StartConnectingProcess` (~l.1205): kontekst gracza, Convert, wypełnienie playlisty, `ent:OnStreamConverted`, potem dopiero sprawdzenie BASS |
| `entities/base_streamradio_gui.lua` | playlista encji, `SyncPlaylistState`, `OnStreamConverted` (prefetch następnego / przeskok zepsutego) |
| `streamradio_core/classes/ui/radio/gui_player_controls.lua` | przyciski playlisty domyślnie ukryte (`PlaylistEnabled = false`) |
| `autorun/server/sv_streamradio_ranks.lua` | wysyła listę grup ULX do `/api/ranks` (dla konsoli dev) |

## Najważniejsze zasady (nie łamać)

- Sekret `sv_streamradio_converter_secret` istnieje **tylko na serwerze** (`FCVAR_PROTECTED`). Nigdy `FCVAR_REPLICATED`.
- Klient = token `v1|steamid|rank|exp|hex(HMAC-SHA256(API_SECRET, "v1|steamid|rank|exp"))`. Format musi być identyczny
  w `auth.go:clientTokenMAC` i `streamradio_converter.lua:HmacSha256`; oba sprawdza wektor testowy
  `HMAC("key","The quick brown fox jumps over the lazy dog") = f7bc83f4…3cd8`.
- Błędy API: zawsze `{"success":false,"error":…,"code":…}`. Lua mapuje **`code`**, nie tekst (`SRC.MapError`).
  Nowy kod = dopisać w `doConvert` (Go) + `SRC.MapError` (Lua) + tabelę w `docs/ARCHITEKTURA.md`.
- Limit długości obowiązuje też dla trafień w cache i dla czekających na tę samą konwersję.
- Rate limit dotyczy tylko „prawdziwej pracy” (nowa konwersja, lookup); trafienie w cache jest zawsze tanie.
- `ENT:SetPlaylist` działa tylko na serwerze, a serwer zwykle nie ma gm_bass3 → wszystko, co dotyczy playlisty,
  musi się dziać w `stream.lua` **przed** `if not self.State.HasBass and SERVER`.
- Schemat SQLite musi zostać kompatybilny ze starymi bazami (migracje przez `hasColumn` + `ALTER TABLE`), czasy jako
  tekst UTC `YYYY-MM-DD HH:MM:SS`.
- yt-dlp wymaga Node ≥ 22 (`YTDLP_JS_RUNTIME=node`); Node 20 jest odrzucany jako „unsupported”.
- Kod Lua w addonie używa GMod-owych rozszerzeń (`continue`, `!=`) – czysty LuaJIT ich nie zna.

## Budowanie i testy

```bash
cd yt-converter-server
gofmt -l . && go vet ./... && go test ./...
YTDLP_PATH=$PWD/testdata/fake-ytdlp YTDLP_JS_RUNTIME=none API_SECRET=test-secret-0123456789abcdef \
  DATA_DIR=/tmp/ytc/data CACHE_DIR=/tmp/ytc/cache go run ./cmd/server -env none
docker compose up -d --build          # produkcyjnie
```

Ręczne sprawdzenie API (klucz serwera):

```bash
curl -s -X POST localhost:9999/api/convert -H "X-SR-Key: $API_SECRET" -d '{"url":"https://youtu.be/abcdefghijk","steamid":"STEAM_0:1:1","rank":"user"}'
```

### Pułapki środowiska Claude Code (sandbox w chmurze)

- YouTube blokuje IP sandboxa („Sign in to confirm you're not a bot”) → testuj z `testdata/fake-ytdlp`.
- Docker: demon trzeba uruchomić (`dockerd &`); Docker Hub zwraca 429 → `docker pull mirror.gcr.io/library/<obraz>`
  i `docker tag` na nazwę z Dockerfile (działa też dla `mwader/static-ffmpeg`).
- Proxy przechwytuje TLS: do `docker build` w sandboxie użyj kopii Dockerfile z dodanym CA
  (`--build-context ccr=/root/.ccr`, `COPY --from=ccr ca-bundle.crt …`, `PIP_CERT`, `SSL_CERT_FILE`) – **nie commitować**.
- Lua można skompilować/przetestować w LuaJIT przez `pip install lupa` (`from lupa.luajit21 import LuaRuntime`) z atrapami
  API GMod; `continue` zamienić przed `loadstring`.

## Gdzie szukać, gdy…

| objaw | zacznij od |
|---|---|
| gracz widzi „conversion failed” | log backendu `conversion failed … err=` → `ytdlp.go:Convert` / stderr yt-dlp |
| 401 u klientów | token: `streamradio_converter.lua` (wysyłka `NET_TOKEN`), `auth.go:verifyClientToken`, czas serwera GMod (`exp`) |
| playlista nie przechodzi dalej | `base_streamradio_gui.lua:OnStreamConverted`, tryb pętli = playlist, `SRC.IsItemError` |
| zła ranga/limity | `config.go:LimitsFor`, `rank-limits.json`, ranga w tokenie (`SafeRank`) |
| dysk się zapełnia | `MAX_CACHE_SIZE_MB`, `stream.go:janitor/enforceCacheSize` |
| YouTube przestał działać | aktualizacja yt-dlp (`YTDLP_VERSION` w Dockerfile/compose albo `YTDLP_AUTO_UPDATE=1`), cookies |

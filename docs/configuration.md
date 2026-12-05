# Configuration

<sub>[Back to the README](../README.md)</sub>

| Variable | Default | Purpose |
|---|---|---|
| `STEMDECK_DEMUCS_DEVICE` | auto | Force Torch device: `cuda` (NVIDIA, or AMD with a ROCm build of torch), `mps`, or `cpu`. |
| `STEMDECK_DEMUCS_MODEL` | `htdemucs_6s` | Demucs model name. |
| `STEMDECK_JOBS_DIR` | `./jobs` | Where job directories land. |
| `STEMDECK_DATA_DIR` | (none) | Portable mode root; sets all sub-dirs below to live inside it. |
| `STEMDECK_CACHE_DIR` | `<data>/cache` | Torch model cache directory. |
| `STEMDECK_DOWNLOADS_DIR` | `<data>/downloads` | yt-dlp download scratch space. |
| `STEMDECK_MODELS_DIR` | `<data>/models` | Demucs model weights directory. |
| `STEMDECK_LOGS_DIR` | `<data>/logs` | Log file output directory. |
| `STEMDECK_FFMPEG_DIR` | (none) | Directory containing a bundled ffmpeg binary. |
| `STEMDECK_FFMPEG` | `ffmpeg` | Path to the ffmpeg executable. |
| `STEMDECK_FFPROBE` | `ffprobe` | Path to the ffprobe executable. |
| `STEMDECK_FPCALC` | `fpcalc` | Path to Chromaprint's fpcalc, used for song fingerprinting when FFmpeg has no chromaprint muxer. |
| `STEMDECK_MAX_DURATION_SEC` | `1200` | Reject audio longer than this (seconds). |
| `STEMDECK_PERSIST_LIBRARY` | (none) | `0` turns **Automatically delete finished tracks** on for an install that has not saved that setting; unset or any other value keeps every track. A choice saved in Settings wins. `run.sh` sets `1`. |
| `STEMDECK_JOB_TTL_SECONDS` | (none) | Seeds the number of days **Automatically delete finished tracks** waits (rounded to days, 1 to 365) when that setting has not been saved; unset, 30 days. |
| `STEMDECK_MAX_PENDING_JOBS` | `20` | Max queued uploads (1 to 200) before returning 503. |
| `STEMDECK_MAX_PENDING_URL_JOBS` | `200` | Max queued link imports (1 to 500). |
| `STEMDECK_STEM_FORMAT` | `wav` | How new songs' stems are stored: `wav` or `mp3`. Songs already in the library keep their format. A choice saved in Settings wins over this. |
| `STEMDECK_STEM_MP3_KBPS` | `128` | MP3 stem bitrate: `128`, `192` or `256` (constant bitrate). Used only with `mp3`. |
| `STEMDECK_TIMEOUT_FFMPEG` | `300` | ffmpeg subprocess timeout (seconds). |
| `STEMDECK_TIMEOUT_ANALYZE` | `120` | Audio analysis timeout (seconds). |
| `STEMDECK_TIMEOUT_DEMUCS_STALL` | `1800` | Kill Demucs if no output for this many seconds. |
| `STEMDECK_VIDEO_ENCODER` | (none) | H.264 encoder of the video export: `auto`, `cpu`, `h264_nvenc`, `h264_vaapi`, `h264_qsv`, `h264_amf` or `h264_videotoolbox`. Wins over the choice saved in Settings; `cpu` always uses libx264. Any other value is ignored with a warning in the log. |
| `STEMDECK_VAAPI_DEVICE` | (none) | The one render node VAAPI may use, such as `renderD129` or `/dev/dri/renderD129`. Unset, every `/dev/dri/renderD*` node is tried in number order. |
| `STEMDECK_TIMEOUT_VIDEO_RENDER` | `300` | Shortest time limit of a video export (seconds). The limit is six seconds per second of video, within this floor and the ceiling below. |
| `STEMDECK_TIMEOUT_VIDEO_RENDER_MAX` | `21600` | Longest time limit of a video export (seconds). |
| `STEMDECK_TIMEOUT_VIDEO_ENCODER_PROBE` | `20` | Time limit of one test encode of a graphics card encoder (seconds). |
| `STEMDECK_TIMEOUT_VIDEO_GPU_STALL` | `60` | A graphics card export whose progress stops this long is redone on the CPU (seconds). |
| `STEMDECK_TIMEOUT_VIDEO_VALIDATE` | `120` | Shortest time limit of the check that decodes a finished graphics card export (seconds); longer exports get one second per second of video. |
| `STEMDECK_IDLE_UNLOAD_MINUTES` | `10` | Minutes with no separation or analysis running before the separation worker and the beat model are unloaded from memory, at most `1440`; `0` keeps them loaded. The next track loads them again and starts a few seconds later. Unloading frees the graphics card's memory, and another program may take it meanwhile, so the next separation on the GPU can fall back to the CPU. A value saved through `POST /api/settings` (`idle_unload_minutes`) wins over this. |
| `STEMDECK_SSL_CERT` | (none) | PEM certificate; set with the key below to serve https directly. |
| `STEMDECK_SSL_KEY` | (none) | PEM private key for the certificate above. |
| `STEMDECK_HTTPS_PORT` | (none) | Serve https on this port *in addition* to the main listener. Set by the desktop app and by `run.sh`; see below. |
| `STEMDECK_PUBLIC_URL` | (none) | The `http(s)://` address Settings > Network shows and turns into a QR code, in place of the detected LAN addresses. Set it when other devices reach StemDeck through an address the server cannot see: a container on a bridge network, a reverse proxy, or a tunnel. Anything other than an http(s) URL with a host is ignored with a warning in the log. |

`run.sh` also reads: `HOST` (default `0.0.0.0`), `PORT` (default `8000`), `HTTPS_PORT` (default `8444`, `0` turns https off), `RELOAD=1` (enable uvicorn auto-reload for development), `FOREGROUND=1` (run in foreground instead of backgrounding).

### Who can reach StemDeck

While **Make StemDeck available on your network** is off, the desktop app's
backend listens on `127.0.0.1` only and there is no https listener, so other
devices cannot connect. Turning the setting on or off restarts the backend on
the same port, which takes a few seconds. If a separation is running, StemDeck
asks first, because the restart stops it; the song then waits in the queue,
paused.

StemDeck also checks every request itself: while the setting is off, a request
from another device gets a 403. On the desktop this covers the moment between
saving the choice and the restart that applies it. Docker and `run.sh` listen
on every interface whatever the setting says, so for them the 403 is the whole
control.

### Serving other devices: why https is not optional

Transpose is built on `AudioWorklet`, and browsers grant that only to a
**secure context**. `https://` and `localhost` qualify. A plain
`http://192.168.1.20:8000` does not, so a phone reaching StemDeck over plain
http gets working playback and a key control that cannot do anything. There is
no fallback worth shipping: driving the same DSP from a `ScriptProcessorNode`
measured around 5% of the audio missing, because that node type drops buffers
on its own at every size.

So a server that other devices will use terminates TLS, one of three ways:

1. **A reverse proxy** (SWAG, Nginx Proxy Manager, Traefik, Caddy). The usual
   self-hosted shape, and the best one if you already run it. StemDeck reads
   `X-Forwarded-Proto` and the RFC 7239 `Forwarded` header, so an https browser
   over a plain-http upstream hop is recognised as secure and served normally.
2. **StemDeck itself**, by pointing `STEMDECK_SSL_CERT` and `STEMDECK_SSL_KEY`
   at a certificate and key. uvicorn serves them directly; no extra package is
   installed for this. `./run.sh start` does it for you: it serves https on
   `HTTPS_PORT` (8444) next to the http listener, with a self-signed
   certificate it creates once in `.run/certs/` (10 years, covering localhost,
   the hostname and the LAN IPv4s at that moment) and then reuses. It never
   regenerates it, so a phone that accepted it once keeps working; delete the
   two files to issue a new one, for example after the IP changes. Without
   `openssl` it starts http only.
3. **A private overlay network** such as Tailscale, whose addresses are already
   https.

Reaching a plaintext non-local origin with none of those in place is refused
with a 403 that explains this, rather than served as an app that is quietly
half-broken. Loopback is always served, so turning this on can never lock the
host out of its own server.

### The desktop app runs two listeners

The desktop app does the same thing without being configured, because it has
two audiences that need opposite things.

- **Plain http on `127.0.0.1`** for its own window. Loopback is already a
  secure context, so nothing is lost, and it is the only scheme that works: a
  self-signed certificate would raise a warning page the app window has no way
  to click through.
- **https on the LAN**, port 8443 by default, for phones and other computers.
  This is the address Settings shows and the QR code points at. It runs only
  while network access is on.

Both listeners serve the same process, so there is one library, one queue and
one Demucs worker either way.

The certificate is generated on your own machine the first time you enable
network access, and lives in `<data>/certs/` beside `jobs/` and
`settings.json`. Nothing is shipped in the download: a certificate in the
release would publish its private key to everyone who downloaded it, which is
worse than plain http because it looks secure. It is regenerated automatically
when your machine's addresses change or the certificate is close to expiring.

Because it is signed by nobody, **your phone will show a "your connection is
not private" warning the first time**. Tap Advanced, then Continue. Once per
device, per computer. Settings says so, in red, next to the toggle.

## Environment variables for the desktop app

These are for development and testing. Release builds only recognize the variables marked "release".

| Variable | Platform | Scope | Description |
|---|---|---|---|
| `STEMDECK_DATA_DIR` | all | release | Override the user data directory (default: platform-standard location) |
| `STEMDECK_ROOT` | all | release | Override the app root directory (default: derived from executable path) |
| `STEMDECK_PYTHON` | all | **debug builds only** | Override the Python executable path |
| `STEMDECK_FFMPEG_URL` | Windows, macOS | release | Override the FFmpeg download URL |
| `STEMDECK_FFPROBE_URL` | macOS | release | Override the ffprobe download URL |

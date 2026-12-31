# Decisions

## Release codename
- v0.1.0 codename is **Aurora**.
- Every release uses a short sky/nature theme codename (examples: Aurora, Borealis, Solstice, Nimbus). The codename is recorded in README, `--version`, and release notes.

## Audio backend
- Primary: supervised `mpv` process with JSON IPC (`--input-ipc-server`).
- Why: real streaming/codec/ICY handling, reliable mute/volume without stopping stream, clean process-group shutdown, and no fragile hand-written libmpv ABI bindings in the first release.
- Evidence from probes: mpv IPC loadfile/metadata/audio-params/playback-restart events observed on a live station; mute produced true silence at the Pulse sink (RMS 0.0) while stream stayed alive.
- Fallbacks documented: GStreamer `playbin` (spectrum-capable) and direct libmpv FFI (future).

## Network/TLS
- Blood `http.Client` + `tls.Unaudited` was proven with a live HTTPS Radio Browser request in a probe before integration.
- Every Radio Browser request sends `User-Agent: BloodFM/0.1 (Linux; blood-lang)`.

## TUI
- Built on `pkg/terminal` host raw mode + ANSI truecolor rendering.
- A custom frame renderer is used for deterministic layout and to keep dependencies small.

## Persistence
- XDG config dir: `${XDG_CONFIG_HOME:-~/.config}/blood-fm/`.
- Files: `stations-cache.json`, `favorites.json`.
- Cache/favorites decode errors are treated as empty data (never crash on startup).

# Audio and Backends

## Current backend (Aurora v0.1.0)
- **mpv JSON IPC** (default): Blood FM spawns `mpv --no-video --idle=yes --input-ipc-server=<sock>` and controls it via Unix socket commands.
- Used for: load/play URL, stop, pause/unpause, mpv volume/mute properties, metadata/codec/bitrate/buffer polling.
- System volume/mute keys in TUI use `wpctl` (PipeWire) with `pactl` fallback; mpv volume is kept in sync.

## Why mpv
- Reliable stream/protocol support (HTTP/HTTPS/ICY/HLS/etc.) on Linux.
- Keeps Blood FM as a control plane/TUI while delegating decoding/playback.
- JSON IPC gives simple observable state.

## Operational notes
- `q` quits TUI and closes mpv.
- `x` stops playback but keeps mpv process/session manageable.
- `--stop` sends SIGTERM to the recorded session pid (and cleans socket/session file).

## Future/alternate backends
- GStreamer (spectrum/bus/visualization pipeline).
- Native/libmpv FFI.
- External demod bridges for SDR/DVB (rtl_fm/SatDump/tvheadend -> mpv/FIFO/HTTP).

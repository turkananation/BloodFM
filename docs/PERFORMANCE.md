# Performance

- Main loop uses a 50ms input read deadline and ~100ms UI/audio poll tick.
- Rendering is a single ANSI frame per tick (simple full redraw) sized to terminal.
- Network fetches are synchronous on startup/search in v0.1.0; this keeps code simple but can block the UI briefly on slow DNS/API.
- Audio playback runs out-of-process in mpv; IPC reads are non-blocking.
- Visualizer uses lightweight synthesized/fallback levels unless a real FFT backend feeds bins.

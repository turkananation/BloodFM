# Architecture

## Module map
- `src/main.blood`: CLI, terminal lifecycle, signal handling, event loop, key handling, session/stop/reconnect.
- `src/app.blood`: app state, tabs/browse modes, selection, favorites/reconnect helpers.
- `src/audio.blood`: mpv process supervision + JSON IPC control/telemetry.
- `src/radio_browser.blood`: Radio Browser DNS/HTTP discovery + JSON parsing + filters/click reporting.
- `src/config.blood`: XDG paths, cache/favorites/session JSON load/save.
- `src/db.blood`: SQLite store (favorites, recent, settings, station_cache) via `sqlite3` CLI.
- `src/visualizer.blood`: spectrum visualizer state/render.
- `src/tui/theme.blood`: color/style constants.
- `src/tui/layout.blood`: layout math + scroll/visible-row helpers.
- `src/tui/render.blood`: ANSI frame renderer.

## Runtime flow
1. Parse CLI args (`--help`, `--api-smoke`, `--stop`, `--version`).
2. Resolve XDG paths and initialize audio engine/session.
3. Load cached stations (DB/JSON), refresh top stations from Radio Browser.
4. Restore lightweight settings (last tab/name) and enter raw terminal TUI loop.
5. On tick: telemetry, mpv IPC poll, reconnect policy, visualizer, render.
6. On keys: browse/play/search/favorite/volume/sleep/stop/quit.
7. On exit: persist settings/favorites/cache, clear session, stop mpv, restore terminal.

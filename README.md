# BLOOD FM — Aurora (v0.1.0)

Blood FM is a Linux terminal internet radio player written in Blood 0.0.28. **Aurora** is the v0.1.0 codename. Every release uses a sky/nature codename (Aurora, Borealis, Solstice, ...).

## Features
- Live Radio Browser stations (DNS SRV mirror discovery, servers endpoint, `de1` fallback).
- Real audio playback via `mpv` JSON IPC (play/stop, metadata, reconnect, clean shutdown).
- System volume control/mute via `wpctl` (TUI volume matches system bar).
- Browse modes: Favorites, Top Clicks, Countries, Languages, Search.
- SQLite local storage (`bloodfm.sqlite3`) for favorites/recent/settings/station cache; JSON cache/favorites fallback.
- TUI: 3-column Blood FM layout, spectrum visualizer, station/signal card, logs/history, sleep timer.
- Background-session stop command (`--stop`).

## Build / Run
```bash
blood build
./blood_fm --help
./blood_fm --api-smoke
./blood_fm
```

## CLI
- `./blood_fm` — launch TUI
- `./blood_fm --api-smoke` — live Radio Browser smoke test (prints mirror + first 3 playable stations)
- `./blood_fm --stop` — stop background radio session
- `./blood_fm --version`
- `./blood_fm --export-favorites [file]` — export favorites/settings
- `./blood_fm --import-favorites <file>` — import favorites/settings
- `./blood_fm --help`

## In-app keys
- `j/k` or `↑/↓` — move selection (stations/countries/languages)
- `Enter` — play selected station / open selected country or language
- `n` / `p` — next / previous station (play)
- `Space` — toggle system mute
- `+` / `-` — system volume up/down (5%)
- `x` — stop playback (keep TUI open)
- `q` — quit TUI and stop radio
- `/` — search stations by name (`Esc` cancel, `Enter` apply)
- `r` — random station
- `f` — favorite/unfavorite selected station (saved to SQLite + JSON)
- `z` — sleep timer cycle: off / 15m / 30m / 60m
- `1` Favorites, `2` Top, `3` Countries, `4` Languages, `5` Search
- `Tab` — cycle tabs (Top -> Countries -> Languages -> Favorites)
- `Esc` — back to station list / cancel search
- `m` — toggle mini player mode
- `d` — station details
- `t` — cycle theme (persisted)
- `g` — manual sync/refresh
- `:` — command mode
- `?` — toggle help overlay

## Data paths
- Config: `${XDG_CONFIG_HOME:-~/.config}/blood-fm/`
- SQLite: `~/.config/blood-fm/bloodfm.sqlite3`
- Cache: `~/.config/blood-fm/stations-cache.json`
- Favorites JSON: `~/.config/blood-fm/favorites.json`
- Session: `~/.config/blood-fm/session.json`

## Docs
See `docs/` for architecture, audio, UI, data/network, testing, operations, decisions, and roadmap.

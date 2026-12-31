# UI Guide (Aurora v0.1.0)

## Layout
- Top status bar: `AURORA v0.1.0 - BLOOD FM Radio - ::STATE::` + CPU/BFR/UTC/local clock.
- Left column: **STATIONS** (current list) + **STATION DIRECTORY & FAVORITES**.
- Center: **NOW PLAYING** spectrum visualizer + station metadata + VU/buffer/system-volume/sleep/net card.
- Right: **TUNER & CONTROL**, **STREAM INFO / LOG**, **PLAYLIST / HISTORY**.
- Bottom footer: keybindings.

## States
`STOPPED`, `CONNECTING`, `STREAMING`, `PAUSED`, `RECONNECTING`, `ERROR`.

## Keys
- `j/k` or `↑/↓`: move selection (stations/countries/languages/tags)
- `Enter`: play selected station / open selected country-language-tag
- `n` / `p`: next/previous station (play)
- `Space`: toggle system mute (wpctl)
- `+/-`: system volume up/down (5%)
- `x`: stop playback (keeps TUI open)
- `q`: quit TUI and stop radio
- `/`: search (Esc cancel, Enter apply)
- `r`: random station
- `R`: retry/reconnect selected station
- `f`: favorite/unfavorite selected station (SQLite + JSON)
- `z`: sleep timer cycle (off/15m/30m/60m)
- `1` Favorites, `2` Recent, `3` Top, `4` Countries, `5` Languages, `6` Tags, `7` Search
- `Tab`: cycle tabs
- `Esc`: back to station list / cancel search
- `m`: toggle mini player mode
- `?`: toggle help overlay (Esc/? closes)

## Notes
- Mouse mode is disabled (keyboard-first TUI).
- Volume controls system volume via PipeWire `wpctl`.
- `--stop` from shell stops a background session.

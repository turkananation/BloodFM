# Operations

## Runtime dependencies
- `mpv` (required for audio)
- `wpctl` (PipeWire/WirePlumber; required for system volume/mute controls)
- `dig` (optional; SRV discovery; fallback exists)
- `sqlite3` (required for local DB features)

## Run
```bash
./blood_fm                 # TUI
./blood_fm --api-smoke     # live Radio Browser smoke
./blood_fm --stop          # stop background session
./blood_fm --export-favorites [file]
./blood_fm --import-favorites <file.json>
./blood_fm --help
```

## Config/data paths
- `${XDG_CONFIG_HOME:-~/.config}/blood-fm/bloodfm.sqlite3`
- `${XDG_CONFIG_HOME:-~/.config}/blood-fm/stations-cache.json`
- `${XDG_CONFIG_HOME:-~/.config}/blood-fm/favorites.json`
- `${XDG_CONFIG_HOME:-~/.config}/blood-fm/session.json`
- `${XDG_RUNTIME_DIR:-/tmp}/blood-fm/mpv.sock`

## Troubleshooting
- No sound: confirm `mpv --version` and selected station URL is playable.
- No volume control: confirm `wpctl get-volume @DEFAULT_AUDIO_SINK@` works.
- No stations: run `--api-smoke`; check network/DNS.
- DB issues: delete `bloodfm.sqlite3` (loses local favorites/recent/settings) and restart.
- Offline mode is automatic when Radio Browser fetches fail; cached data is used.
- Stuck background playback: `./blood_fm --stop`.

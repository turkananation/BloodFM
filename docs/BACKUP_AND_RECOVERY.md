# Backup and Recovery

## Backup
Copy:
- `~/.config/blood-fm/bloodfm.sqlite3` (favorites/recent/settings/station cache)
- `~/.config/blood-fm/favorites.json` (fallback/export-friendly)
- `~/.config/blood-fm/stations-cache.json` (optional)

## Restore
Place files back in `${XDG_CONFIG_HOME:-~/.config}/blood-fm/`.

## Reset
- Remove `bloodfm.sqlite3` to reset local DB state.
- Remove `stations-cache.json` to force fresh top-station fetch.
- Remove `session.json` if stale (or run `./blood_fm --stop`).

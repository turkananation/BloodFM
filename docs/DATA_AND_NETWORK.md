# Data and Network

## Radio Browser
- Discovery:
  - SRV lookup: `_api._tcp.radio-browser.info` via `dig +short -t SRV` (best effort)
  - Fallback server list: `https://all.api.radio-browser.info/json/servers`
  - Hard fallback: `https://de1.api.radio-browser.info`
- Endpoints used:
  - `/json/stations/topclick/200?hidebroken=true`
  - `/json/stations/search?name=<q>&hidebroken=true&limit=100`
  - `/json/countries?order=stationcount&reverse=true&hidebroken=true`
  - `/json/languages?order=stationcount&reverse=true&hidebroken=true`
  - `/json/tags?order=stationcount&reverse=true&hidebroken=true&limit=200`
  - `/json/stations/bycountry/<name>?hidebroken=true&order=clickcount&reverse=true&limit=200`
  - `/json/stations/bylanguage/<name>?hidebroken=true&order=clickcount&reverse=true&limit=200`
  - `/json/stations/bytag/<name>?hidebroken=true&order=clickcount&reverse=true&limit=200`
  - `/json/url/<stationuuid>` (best effort click count)
- Header: `User-Agent: BloodFM/0.1 (Linux; blood-lang)`

## Persistence
- SQLite DB: `~/.config/blood-fm/bloodfm.sqlite3` (favorites, recent, settings, station_cache)
- JSON cache: `~/.config/blood-fm/stations-cache.json`
- Favorites JSON fallback: `~/.config/blood-fm/favorites.json`
- Session: `~/.config/blood-fm/session.json` (pid/socket/station/url for `--stop`)

## Offline support
- Station lists and browse catalogs (countries/languages/tags/search/top) are cached in SQLite `station_cache`.
- When network fetch fails, cached data is used and UI shows `[OFFLINE]`.
- While offline, Blood FM probes periodically and auto-refreshes when connectivity returns.

## Privacy
- No telemetry to BLOOD FM servers.
- Network calls go to Radio Browser API and selected station stream endpoints.
- System volume control uses local `wpctl`.

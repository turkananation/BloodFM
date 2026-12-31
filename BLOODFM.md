```markdown
Build **BLOOD FM**, a complete, production-structured Linux terminal internet radio player in **blood-lang** matching the flat, high-contrast TUI mockup aesthetic. Do not give a toy skeleton—scaffold the full project, wire it to the live **Radio Browser API** (`https://www.radio-browser.info/`), play real audio out of the laptop speakers, and verify it end-to-end.

### 1. Visual & TUI Specification
- **Palette:** Obsidian background (`#090607`), deep crimson borders/labels (`#7A0C18`), arterial red highlights/meters (`#D91E2A`), high-contrast off-white/red foreground text. Flat rendering—no drop shadows, no glare/bloom.
- **Borders & Font:** Crisp Unicode box-drawing characters (`─ │ ┌ ┐ └ ┘ ├ ┤ ┬ ┴ ┼`), monospace alignment, selected station row inverted in blood red (`#D91E2A` bg).
- **Layout:**
  - **Top bar:** `BLOOD FM`, live state (`::STREAMING::` / `BUFFERING` / `MUTED` / `STOPPED` / `ERR`), buffer health %, CPU/mem readout (if available), local/UTC clock.
  - **Left pane (Stations):** Scrollable directory from Radio Browser API with `>` cursor, favorite star marker (`[*]`), station name, country/tag, bitrate badge, and inverted blood-red active selection. Include a live filter/search input mode (`/`) and category tabs (Favorites, Top Clicks, Local/All, Search Results).
  - **Right pane (Now Playing & Telemetry):**
    - Station name, resolved stream URL host, ICY metadata (`StreamTitle` / track / artist), codec (`MP3`/`AAC`/`OGG`/`OPUS`), bitrate (`kbps`), sample rate, channels, connection status, and reconnect counter.
    - Jagged ASCII / Unicode block-bar (`▁▂▃▄▅▆▇█`) audio spectrum visualizer (driven by real PCM/FFT from the audio backend if exposed, or clean fallback waveform while preserving architecture to swap in real FFT bins).
    - Volume bar + mute indicator, recent played history, and rolling timestamped event log (`Connecting…`, `ICY updated`, `Reconnecting…`).
  - **Bottom bar:** Exact core hints `[j/k] tune  [space] mute  [r] random  [q] quit` plus secondary hints (`[enter] play  [/] search  [+/-] vol`).

### 2. Radio Browser API Integration (`https://www.radio-browser.info/`)
- **Server discovery:** Resolve an active API mirror dynamically via DNS SRV (`_api._tcp.radio-browser.info`) or `https://all.api.radio-browser.info/json/servers`, falling back to `https://de1.api.radio-browser.info` if discovery fails.
- **Proper `User-Agent`:** Send `BloodFM/0.1 (Linux; blood-lang)` on every request.
- **Endpoints to implement:**
  - Fetch top/healthy stations on startup: `GET /json/stations/topclick/50?hidebroken=true` (and optional `topvote` / `bytag`).
  - Search stations by name/tag/country: `GET /json/stations/search?name=...&hidebroken=true&order=clickcount&reverse=true&limit=50`.
  - Report click on tune (per API etiquette): `GET /json/url/{stationuuid}`.
- **Persistence:** Cache the last fetched station list and user favorites locally (`~/.config/blood-fm/` or XDG path) so startup is instant and offline-resilient.

### 3. Audio Playback & Laptop Sound Output
- **Real audio output:** Stream the station's `url_resolved` directly to the laptop's audio device (PulseAudio / PipeWire / ALSA).
- **Backend strategy:** Use the cleanest path available in `blood-lang`:
  - Preferred: direct FFI bindings to `libmpv` (gives streaming, ICY metadata, volume, mute, pause/resume, reconnects, and clean shutdown in one library).
  - Fallback (if `libmpv` FFI is unavailable): supervised child process (`mpv --no-video --idle=yes --input-ipc-server=/tmp/bloodfm.sock` or `ffplay`) controlled via IPC/JSON so mute, volume, ICY metadata polling, and station switching happen without tearing down the UI.
- **Clean lifecycle:** Always stop/kill the audio process or destroy the `mpv` handle and restore terminal raw mode, alternate screen, and cursor visibility on `q`, `SIGINT`, `SIGTERM`, or panic.

### 4. Keybinds & Runtime Behavior
- `j` / `k` or `↑` / `↓`: navigate station list.
- `Enter`: tune & play selected station.
- `space`: toggle mute (keep stream alive).
- `r`: tune to a random station from the current list.
- `+` / `-`: adjust volume (`0–100%`).
- `/`: live search query against Radio Browser API (`Esc` to cancel, `Enter` to apply).
- `f`: toggle favorite on selected station.
- `q`: clean exit.
- **Resilience:** Non-blocking main loop (input + IPC/stream events + 60ms–100ms redraw tick), graceful resize handling (`SIGWINCH`), automatic reconnect with backoff on dropped streams, and clear inline error messages in the log pane.

### 5. Required Full Project Scaffold
Deliver a complete, runnable repository layout (adjust filenames/extensions to match the actual `blood-lang` toolchain):
```text
blood-fm/
├── blood.toml (or native build manifest)
├── README.md
├── src/
│   ├── main.*             # CLI entrypoint, terminal raw-mode guard, event loop
│   ├── app.*              # App state, keybind dispatch, timers, shutdown
│   ├── config.*           # XDG paths, favorites & cache persistence
│   ├── radio_browser.*    # Mirror discovery, HTTP client, JSON parsing, click reporting
│   ├── audio.*            # libmpv FFI or mpv-IPC controller + ICY metadata + volume/mute
│   ├── visualizer.*       # Block-bar spectrum renderer (real levels + fallback mode)
│   └── tui/
│       ├── theme.*        # #090607 / #7A0C18 / #D91E2A ANSI truecolor palette
│       ├── layout.*       # Responsive pane sizing & resize clamping
│       └── render.*       # Box-drawing panes, list scrolling, meters, logs, bottom bar
└── tests/
    ├── radio_browser_test.*
    └── layout_test.*

```

### 6. Build, Live Sound Test & Verification Checklist

After scaffolding, **do not stop at "code written."** Execute and report the results of every step:

1. **Toolchain & deps check:** Verify `blood-lang` compiler/runtime version and check for `mpv` / `libmpv` and an active Linux audio sink (`pactl info` / `wpctl status` / `aplay -l`).
2. **Build & unit tests:** Compile the full project cleanly and run tests covering Radio Browser JSON parsing, station filtering, and layout clamping.
3. **API smoke test:** Run a headless fetch against `radio-browser.info`, confirm at least 10 live stations are returned with valid `url_resolved`, and print the first 3 stations.
4. **Live laptop sound test:** Launch playback on a real station from the API (e.g., SomaFM or top-click stream) for ~5–8 seconds, verify:
* Audio process/handle stays connected (`CONNECTED` / `::STREAMING::`),
* Active audio sink receives non-silent output (`pactl list sink-inputs` / `wpctl status` or backend playback-time/buffer advancing),
* Mute (`space`) and unmute toggle cleanly without exiting,
* Station switch (`r` or `j`+`Enter`) swaps streams cleanly,
* Quit (`q`) leaves zero orphan audio processes and restores the terminal cleanly.


5. **Final report:** Summarize what built, what audio backend was used, any `blood-lang` stdlib/FFI gaps worked around with stubs or IPC, the exact command to run `BLOOD FM`, and proof from the live sound verification output.

```

```

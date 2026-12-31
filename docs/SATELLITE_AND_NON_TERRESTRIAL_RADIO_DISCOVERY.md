# Satellite and Non-Terrestrial Radio: Discovery Report (Blood FM)

**Status:** Discovery / research (no implementation)  
**Date:** 2026-12-31  
**Scope:** How Blood FM (Aurora v0.1.0, Blood 0.0.28, Linux, mpv IPC backend) could listen to free/open non-terrestrial radio and open satellite channels.  
**Audience:** Blood FM maintainers planning a "space/radio" capability.

This report is factual and conservative. "Satellite radio" is often used as marketing for proprietary subscription services; this document separates those from options that are actually free/open to receive.

---

## 1. What "free non-terrestrial radio / open satellite channels" realistically means

### 1.1 What it does NOT mean (proprietary / not legally receivable as open audio)

| Service / class | Reality | Implication for Blood FM |
|---|---|---|
| **SiriusXM (satellite radio, US/CA)** | Proprietary, encrypted, subscription service. Receivers use conditional access; audio stream is not an open URL. | **Not a target.** No legal/open integration path. Do not imply support. |
| **Encrypted pay TV/radio on DVB-S/S2** | Most satellite TV/radio bouquets are encrypted (Conax/Nagravision/etc.). | Only *free-to-air (FTA)* transponders are in scope. |
| **Cellular/non-terrestrial NTN voice/data (3GPP NTN, Starlink, etc.)** | Licensed spectrum, authenticated terminals, not broadcast audio. | Not a radio-listening target. |
| **Private L-band/aviation/military voice** | Often restricted, encrypted, or not intended for general rebroadcast. | Out of scope except where explicitly public and legal to receive locally. |

### 1.2 What it CAN mean (realistic, free/open)

"Free" here means no subscription to the broadcaster and the signal/content is intended to be receivable (or is a public amateur/scientific transmission). "Open" means the modulation/protocol is documented or commonly decoded with open-source tools. **Local legality still applies** (receive-only is generally legal in many jurisdictions, but rules vary; transmitting requires licenses).

#### A. Free-to-air (FTA) satellite radio/TV audio via DVB-S/S2
- **What:** Satellites broadcast unencrypted radio stations and TV audio on DVB-S/S2 (and older DVB-S) transponders. Examples: many European FTA radio bouquets on Astra/Hotbird/Eutelsat (BBC World Service in some beams, Radio France Internationale, Deutsche Welle, national/public broadcasters, ethnic/community radio), free radio channels on other regional beams.
- **How it arrives:** MPEG-TS over DVB-S2, audio typically MPEG-1 L2, AAC, AC-3, or HE-AAC inside the TS.
- **Openness:** Signal is receivable with standard DVB-S2 hardware; channel lists are public (LyngSat, KingOfSat, FlySat). Decryption is not involved for FTA.
- **Caveats:** Requires a dish/LNB pointed at a satellite (or access to a shared DVB headend). Content/availability is regional and changes. "Free-to-air" is not the same as "free to redistribute" - Blood FM should *tune/play*, not restream.

#### B. Weather satellites (direct image/data broadcasts you can turn into audio/imagery)
- **NOAA POES APT (137 MHz, VHF)**: Analog APT (AM/FM of 2400 Hz subcarrier) transmitting live Earth imagery as audio tones. Fully public, no key, receivable with a $25 RTL-SDR + V-dipole.
- **Meteor-M LRPT (137 MHz, digital)**: Digital LRPT (QPSK). Public, but currently fewer active Meteor transmitters; decoding is more involved.
- **GOES HRIT/HRPT, GK-2A LRIT, etc.**: Higher-band (L-band / S-band) with dish/LNA requirements; more complex but public.
- **Value for Blood FM:** APT is literally an *audio signal* - you can listen to the satellite pass as sound (the characteristic chirp/wobble) and optionally decode images. Great "space radio" experience.

#### C. Amateur radio satellites (OSCAR/AMSAT)
- **What:** Amateur radio transponders (FM repeaters, linear transponders SSB/CW, digital) on LEO satellites (SO-50 historically, ISS, AO-91/92, PO-101, etc.; availability changes as satellites deorbit/fail).
- **Legality:** Receiving is generally permitted. **Transmitting requires an amateur radio license** and must follow band plans. Blood FM must be receive-only.
- **Value:** Live off-earth FM voice during passes. Very compelling "tune into a satellite" UX.

#### D. ISS (International Space Station)
- **VHF voice/SSTV events** (145.800 MHz region, ARISS events): public, occasional.
- **APRS digipeater** 145.825 MHz (packet data, not audio content but decodable).
- **Caveats:** Event-driven, not a continuous "station".

#### E. Remote/network SDRs (the most practical no-hardware path)
- **WebSDR** (http://websdr.org) and **KiwiSDR** (http://kiwisdr.com/public): receivers around the world expose a browser UI; some expose audio streams. Users can listen to HF/VHF/UHF including satellite downlinks, amateur bands, shortwave broadcasters, utility stations - without owning SDR hardware.
- **OpenWebRX / OpenWebRX+**: self-hostable web SDR; many public instances.
- **Caveats:** Not a stable "station URL" API in the same way as Radio Browser. Terms of use vary per instance; bandwidth is donated. Some instances allow direct audio stream URLs, others are browser-only WebSocket/WebAudio. Scraping/abuse is a concern; Blood FM should be a polite client.

#### F. Online demodulated / curated space-audio feeds
- Live streams of NASA audio, mission audio, ham repeaters, space-weather radio, Sonification streams (NASA data sonification - not RF but thematically relevant).
- SatNOGS (https://network.satnogs.org) provides a global observation network for satellite telemetry; observations have audio recordings/waterfalls (data, not live broadcast audio in the same way) - useful as metadata/archive, not primary live listening.
- "Space" web radio streams (e.g. SomaFM Mission Control, NASA Third Rock - note Third Rock ended; verify current status) are just normal internet streams - already playable by Blood FM today.

#### G. Terrestrial but "non-standard" radio relevant to the same feature bucket
- **HF shortwave broadcasters** (international radio) via remote SDRs or local SDR - free, public.
- **NOAA Weather Radio** (US, ~162 MHz, terrestrial) - useful but terrestrial.
- **ADS-B / APRS / AIS** - data, not listenable audio (though packet audio can be decoded).

### 1.3 Legal / ethical guardrails (must be reflected in product)

1. **Receive-only by default.** No transmit features. No PTT, no modulation output.
2. **No decryption / no DRM circumvention.** FTA only for DVB.
3. **Respect spectrum law.** Receiving is usually legal; publishing/redistributing decoded communications may not be. The app plays locally.
4. **Respect remote SDR terms.** Rate-limit, identify client, do not hammer public KiwiSDRs/WebSDRs; prefer user-selected instances.
5. **Do not claim SiriusXM/support for proprietary services.**
6. **Amateur transmissions:** listening is fine; make it clear transmit needs a license.

---

## 2. Practical receiving paths on Linux

### 2.1 Path matrix

| Path | Hardware needed | Software needed | What you hear | Latency | Difficulty | Fits Blood FM now? |
|---|---|---|---|---|---|---|
| **Remote web SDR (KiwiSDR/OpenWebRX/WebSDR)** | None (network only) | HTTP/WebSocket client; sometimes just a URL | HF/VHF audio demodulated by server | medium | low-medium | **Partially** if direct audio URL exists; otherwise needs a small bridge/client |
| **Online space audio streams (NASA/public web streams)** | None | none beyond mpv | Curated audio | low | trivial | **Yes, today** (just a station URL) |
| **Local RTL-SDR + FM demod (terrestrial FM / NOAA APT audio / amateur FM sats)** | RTL-SDR (~$25), antenna | `rtl_fm` / `rx_fm` / SoapySDR tools; pipe audio | Live RF demodulated to audio | very low | medium | **Bridgeable** (spawn `rtl_fm` -> pipe/stdout -> mpv) |
| **Local SDR + GQRX/SDR++** | RTL-SDR/HackRF/Airspy | GQRX, SDR++ | Full SDR UX | low | medium (external app) | External companion, not embedded |
| **SatDump (CLI/headless) for satellite passes** | RTL-SDR/Airspy/HackRF + antenna; L-band needs dish+LNA | SatDump | Decoded products; can output audio for some pipelines | medium | medium-high | Bridgeable for recording/decode; live-audio depends on pipeline |
| **DVB-S2 FTA radio channels** | DVB-S2 USB card (e.g. TeVii, TBS, Hauppauge) or PCIe tuner, dish+LNB, DiSEqC | `dvbv5-*`, `tvheadend`, `mumudvb`, `w_scan`, `dvb-apps` | Real broadcast radio channels | low | high (hardware setup) | Bridgeable via local stream URL (tvheadend/mumudvb -> HTTP stream) |
| **SatNOGS observations** | None to browse; hardware to contribute | web API | Observation audio/data recordings | n/a (not live) | low | Metadata/archive browser possible |
| **Direwolf/multimon-ng for packet** | SDR or soundcard | direwolf, multimon-ng | Decoded APRS/packet (text) | low | medium | Not audio; telemetry pane candidate |

### 2.2 Hardware options (receive-only)

#### RTL-SDR (best entry point)
- **Devices:** RTL2832U + R820T2/R860 dongles (RTL-SDR Blog V3/V4). ~$25-40.
- **Range:** ~500 kHz - 1.766 GHz (V4 improves HF via upconverter path; check exact spec). Covers NOAA APT (137 MHz), amateur FM satellites, ISS, 2m/70cm, ADS-B (1090 MHz), FM broadcast.
- **Limits:** ~2.4 MHz bandwidth, 8-bit ADC, RX only, no HF native on V3 (needs upconverter), half-duplex N/A.
- **Linux:** `rtl-sdr` (`rtl_fm`, `rtl_test`, `rtl_sdr`), kernel DVB driver conflict must be blacklisted (`rtl2832`, `dvb_usb_rtl28xxu`).

#### Airspy (better VHF/UHF RX)
- Airspy R2/Mini: better dynamic range, 10 MSPS (R2), good for VHF sat.
- Airspy HF+ Discovery: excellent HF/shortwave.

#### HackRF One
- 1 MHz-6 GHz, TX capable (Blood FM must never use TX), 20 MSPS, 8-bit. More flexible but worse RX sensitivity than Airspy.

#### SDRplay, LimeSDR, USRP
- More capable/expensive; supported via SoapySDR.

#### DVB-S2 USB tuner
- Examples: TBS 5927/5980, TeVii, Geniatech. Needs dish+LNB aimed at target satellite.
- Linux: DVB kernel API (`/dev/dvb/adapterX/*`), tools `dvbv5-scan`, `dvbv5-zap`.

#### Antennas
- NOAA APT/137 MHz sat: V-dipole (137.5 MHz) or turnstile/QFH (better). Line of sight during pass.
- Amateur FM sats: dual-band 2m/70cm handheld yagi or Arrow.
- DVB-S2: parabolic dish + Ku-band LNB (size depends on region/satellite).
- HF/shortwave: longwire, loop, or use a remote KiwiSDR.

### 2.3 Software stack on Linux

| Layer | Tools / libs | Role |
|---|---|---|
| Device access | `librtlsdr`, `SoapySDR` (+ modules), `libairspy`, `gr-osmosdr` | Tune device, read IQ samples |
| Quick demod | `rtl_fm`, `rx_sdr` + `sox`/pipes | Narrowband FM/AM/SSB to audio |
| Full SDR apps | GQRX, SDR++, CubicSDR, SDRuno (not Linux native) | Interactive tuning/waterfall |
| Satellite decode | **SatDump** (recommended, active), NOAA-APT, `aptdec`, `meteor_demod` | Pass recording + demod + decode |
| Packet/data | `direwolf`, `multimon-ng`, `gpredict` (pass prediction) | APRS/packet decode, Doppler/pass schedule |
| DVB | `dvbv5-scan/zap`, `tvheadend`, `mumudvb`, `w_scan2` | Tune DVB-S2, produce channel streams |
| Pass prediction | `gpredict`, `skyfield` (Python), `sgp4` libs, TLE sources (Celestrak) | When/where a satellite is audible |
| Audio routing | `mpv`, `ffmpeg`, `parec`/PipeWire, FIFO/Unix socket | Deliver demodulated audio to player |

### 2.4 Concrete "it works today" command lines (interop reference)

These show what Blood FM would need to orchestrate (or document) as interim bridges:

```bash
# 1) NOAA APT / FM satellite audio (137.1 MHz example) -> play via mpv
# rtl_fm demodulates to raw 48k s16le mono on stdout; mpv reads stdin.
rtl_fm -f 137100000 -M fm -s 48k -g 40 -l 0 | \
  mpv --no-video --demuxer=rawaudio --demuxer-rawaudio-rate=48000 \
      --demuxer-rawaudio-format=s16le --demuxer-rawaudio-channels=1 -

# 2) Wideband FM broadcast (sanity check for RTL-SDR)
rtl_fm -f 99.5M -M wbfm -s 200000 -r 48000 - | \
  mpv --no-video --demuxer=rawaudio --demuxer-rawaudio-rate=48000 \
      --demuxer-rawaudio-format=s16le --demuxer-rawaudio-channels=1 -

# 3) DVB-S2 FTA radio via tvheadend: once tvheadend scans/muxes channels,
# it exposes an HTTP stream URL per channel, e.g.:
mpv http://localhost:9981/stream/channelid/123456?profile=audio
# Blood FM could treat this exactly like a Radio Browser station URL.

# 4) mumudvb / dvbv5-zap -> local RTP/HTTP, then mpv plays the URL.

# 5) Record IQ for later SatDump processing (not live listen)
rtl_sdr -f 137100000 -s 1024000 -g 40 pass.cf32
satdump noaa_apt baseband pass.cf32 products 1024000

# 6) SatDump live pipeline (where supported) can produce outputs; audio
#    availability depends on pipeline - verify per SatDump version/mode.
```

Key observation: **mpv is already a strong bridge**. If a source can be expressed as a URL, a local HTTP stream, a FIFO, or stdin-like pipe (with format hints), Blood FM's existing mpv backend can play it.

---

## 3. How this could integrate into Blood FM's architecture

### 3.1 Current architecture (relevant facts)

- `radio_browser.blood` is the only source provider. It returns `Station { url/url_resolved, name, codec, ... }`.
- `audio.blood` supervises a single `mpv` child and controls it over a Unix JSON IPC socket (`loadfile`, `stop`, volume, mute, metadata/bitrate/buffer observers).
- `app.blood` holds tabs (`Favorites`, `Top`, `Countries`, `Languages`, `Search`), selected station, now-playing telemetry.
- `config.blood` persists cached stations/favorites in XDG paths (and README mentions SQLite at `~/.config/blood-fm/bloodfm.sqlite3`).
- `main.blood` owns the event loop, keybindings, and mode switching.
- No concept of "source type" beyond a playable URL.

This is a good fit for URL-like sources and a manageable fit for local pipeline sources.

### 3.2 Integration strategy (incremental)

#### Phase 0 - No-code / content-only (works now)
- Add curated "Space & Non-Terrestrial" web stream stations (NASA audio, public space-themed web radios, public Icecast/HTTP streams) as a built-in catalog or as favorites/import.
- Add remote SDR instances that expose stable direct audio stream URLs (rare, instance-specific) as manual station entries.
- **Effort:** data only. **Risk:** none.

#### Phase 1 - New source provider: "Web SDR / Space Streams" catalog
- Add a module like `src/sources_space.blood` returning `Station`-compatible entries (or a generalized `Playable` record).
- Source types:
  - static curated catalog (shipped JSON/TOML/blood data) for known-good public streams;
  - optional OpenWebRX/KiwiSDR directory import (metadata only; playback only when a direct stream endpoint is confirmed).
- UI: a new tab/mode (e.g. `5 Space` or repurpose/extend tabs) with categories: `Web Streams`, `WebSDR`, `Satellites (info)`.
- Playback: unchanged mpv `loadfile <url>`.

#### Phase 2 - External demodulator bridge (local SDR audio)
- New module `src/sdr_bridge.blood` that supervises a demod pipeline process (e.g. `rtl_fm`) and exposes audio to mpv.
- Two wiring options:
  1. **Pipe to stdout -> mpv stdin**: spawn `rtl_fm ...` with stdout piped; spawn mpv reading `fd://0` / `--demuxer=rawaudio ... -`. This conflicts with current "one long-lived mpv" model (mpv would be tied to the pipeline). Feasible as a special playback mode.
  2. **Local FIFO / local HTTP / Unix pipe**: `rtl_fm` writes raw PCM to a FIFO; mpv reads the FIFO path. Or run a tiny local HTTP chunked server. Keeps mpv `loadfile` model.
  3. **Named pipe + `socat`/`ffmpeg`**: bridge raw PCM to a local HTTP stream mpv can consume (`ffmpeg -f s16le -ar 48000 -ac 1 -i pipe:0 -f mp3 http://127.0.0.1:...`).
- App state needs a "source kind": `StreamUrl | LocalPipeline | DvbChannel`.
- Cleanup becomes more complex: stop demod process + mpv + remove FIFO/socket.

#### Phase 3 - DVB-S2 FTA channels
- Integrate as *channel sources* discovered from:
  - a local tvheadend instance (HTTP API -> channel list + HTTP stream URLs) - **cleanest**;
  - or `dvbv5-scan` output / channels.conf import.
- mpv already plays MPEG-TS/HTTP streams; FTA channel playback is mostly a directory/import problem.

#### Phase 4 - Native DSP/demod (long-term, major effort)
- Native IQ capture and demodulation in Blood. See gaps below. This is a large project; only worth it if Blood FM wants to be a self-contained SDR radio, not just a player.

### 3.3 Proposed data model extension

Current station is URL-centric (`radio_browser.Station`). A minimal generalization:

```text
PlayableSource {
  id: str
  name: str
  kind: "http_stream" | "dvb_http" | "sdr_pipeline" | "websdr" | "file"
  url: str                 # for http/file
  pipeline: PipelineSpec?  # for local demod
  tags/country/codec/bitrate... (reuse existing fields)
}

PipelineSpec {
  program: str             # e.g. "rtl_fm"
  args: Vec<str>
  audio_format: "s16le" | "f32le" | ...
  sample_rate: u32
  channels: u16
}
```

This keeps backward compatibility: existing Radio Browser stations map to `kind=http_stream`.

### 3.4 mpv control implications

`audio.blood` is already close to what's needed:
- It can `loadfile` a URL - works for web streams, tvheadend URLs, local HTTP.
- For raw PCM FIFOs/stdin-like sources, mpv needs demuxer hints. Current `send_loadfile` sends only `["loadfile","<url>","replace"]`; it would need optional per-source options (`demuxer=rawaudio`, rate/format/channels) via `set_property`/`loadfile` options or `--demuxer-lavf-o`.
- `observe_property` set is already useful (metadata, codec, bitrate, buffer, paused-for-cache).
- Reconnect logic assumes a URL; pipeline sources need "restart pipeline process" semantics.

### 3.5 UX concept (fits current TUI)

```
[ TOP ] [ COUNTRIES ] [ LANGUAGES ] [ FAVORITES ] [ SPACE ]
                                                      ^
                                                new tab/mode

SPACE categories:
  > Live Web Streams (NASA / space audio / curated)
    SDR Web Receivers (KiwiSDR/OpenWebRX bookmarks)
    Satellite Passes (NOAA/Meteor/ISS - needs SDR)
    FTA DVB Radio (needs DVB tuner + tvheadend/channels)
    SatNOGS Observations (browse recent)
```

Now-playing pane can show source-specific telemetry: frequency, modulation, satellite name, pass elevation/time-left, Doppler correction status, SNR (when available).

---

## 4. Gaps: what Blood would need

### 4.1 Blood language/runtime gaps (for native implementation)

Blood FM currently uses Blood std/http/sys/terminal/bytes/json. Native satellite/SDR support would require:

| Gap | Why needed | Notes |
|---|---|---|
| **Child process pipes/stdin/stdout control** | `rtl_fm` bridge needs piping stdout; current code spawns mpv with null stdio. | `std.sys.Process`/spawn options would need pipe handles. |
| **Non-blocking pipe/FIFO read/write** | Read demodulator output / feed mpv. | `std.os` fd APIs exist at some level (used for IPC socket) but pipeline ergonomics are unknown. |
| **Raw socket/UDP support** | DVB tools, RTP, local stream bridges. | May exist via std.net/http; verify. |
| **Binary buffer/typed array primitives** | IQ samples (complex float32/int16), FFT buffers. | Performance-sensitive; Blood 0.0.x runtime perf characteristics matter. |
| **FFT/DSP primitives** | Waterfall/spectrum, FM/AM demod, APT decode. | Needs fast numeric loops or C FFI. |
| **C FFI / native bindings** | librtlsdr, SoapySDR, libdvbv5, liquid-dsp, fftw. | Critical for real SDR device access. |
| **Threading / async workers** | DSP + UI + audio should not block 100ms TUI loop. | Blood has effects/async model; real-time DSP is demanding. |
| **Math (sin/cos/atan2, complex)** | DSP, Doppler, pass prediction. | stdlib availability to confirm. |
| **File format parsers** | TLE, channels.conf, DVB scan files, WAV/IQ. | Straightforward but work. |

### 4.2 Domain/library gaps

| Capability | Needed for | Interim Linux tool |
|---|---|---|
| RTL-SDR device binding | Local SDR capture | `rtl_fm`, `rtl_sdr`, `rx_sdr` (Soapy) |
| SoapySDR binding | Multi-device SDR support | `SoapySDRUtil`, `rx_sdr` |
| IQ sample handling (CF32/CS16/CU8) | All SDR | `rtl_sdr` files, `csdr` |
| FM/AM/SSB demodulation | Live audio from SDR | `rtl_fm`, `csdr`, `gqrx`, SDR++ |
| FFT / waterfall data | Visual spectrum UI | `fftw3`, GPU not needed for small FFTs |
| APT decoder (NOAA) | Weather satellite images/audio | `noaa-apt`, `aptdec`, `SatDump` |
| LRPT/QPSK demod (Meteor) | Digital weather sat | `SatDump`, `meteor_demod` |
| DVB-S/S2 tuning/demux | FTA radio channels | `dvbv5-zap`, `tvheadend`, `mumudvb` |
| MPEG-TS demux | Extract radio/audio PID | `ffmpeg`, tvheadend |
| TLE fetch + SGP4/SDP4 propagation | Satellite pass prediction | `gpredict`, `skyfield`, `sgp4` C lib |
| Doppler correction | LEO satellite tuning | `gpredict` (can control rig), manual calc |
| WebSDR/KiwiSDR client protocol | Remote SDR tuning | browser protocols; OpenWebRX has API-ish endpoints (varies) |
| SatNOGS API client | Pass/observation metadata | public REST API (`network.satnogs.org/api/`) |
| Audio resampling/format conversion | Pipeline glue | `sox`, `ffmpeg` |

### 4.3 Interim bridge architecture (recommended before native DSP)

The pragmatic path is **orchestration, not reimplementation**:

```text
[RTL-SDR] --usb--> [rtl_fm / rx_fm] --PCM pipe/FIFO--> [mpv] <--IPC-- [Blood FM]
[RTL-SDR] --usb--> [SatDump live/record] --files/audio--> [mpv]       [Blood FM]
[DVB-S2]  --usb--> [tvheadend/mumudvb] --HTTP stream--> [mpv] <--IPC-- [Blood FM]
[Remote SDR] -----HTTP/WS audio-----------------------> [mpv] <--IPC-- [Blood FM]
[SatNOGS API] ----HTTP metadata------------------------> [Blood FM catalog]
```

Blood FM remains the TUI/control plane. Specialized tools remain the DSP/radio plane. This matches Blood FM's existing design: it already delegates audio playback to `mpv` rather than decoding audio itself.

### 4.4 Packaging/runtime dependencies (if bridges are used)

- Required today: `mpv`, `dig` (optional for SRV).
- Optional for SDR mode: `rtl-sdr` (`rtl_fm`), `sox`/`ffmpeg`, `SatDump`.
- Optional for DVB mode: `dvbv5-apps`/`w_scan2`, or `tvheadend`.
- Optional for pass prediction: `gpredict` or a bundled TLE+SGP4 implementation.
- Blood FM should detect tool presence and degrade gracefully (show "install rtl-sdr to enable local SDR").

---

## 5. Creative but grounded feature ideas for a "space/radio" mode

### 5.1 High-value, low-risk ideas

1. **Space Streams tab (immediate).**
   - Curated catalog: NASA live audio/public mission audio where available, ISS event streams when active, space-themed internet radio, NOAA weather radio internet relays.
   - Implemented as static data + normal `Station` URLs. No new backend.

2. **"Earth Receiver" bookmarks for remote SDRs.**
   - User-managed bookmarks to KiwiSDR/OpenWebRX instances with frequency/mode presets (e.g. "HF 15 MHz shortwave", "2m amateur satellite band").
   - Open in browser as fallback, or play direct audio endpoint when known.
   - Honest UX: "opens external receiver" vs "plays in Blood FM".

3. **Satellite pass board (informational, no SDR required).**
   - Fetch TLEs from Celestrak for selected satellites (NOAA-15/18/19, ISS, amateur sats).
   - Show next pass time, max elevation, AOS/LOS countdown in a side pane.
   - Uses SGP4 math; no radio hardware needed. Makes the app feel "space-aware".

4. **NOAA APT "listen to a pass" (RTL-SDR bridge).**
   - User picks satellite + frequency; Blood FM computes next pass window.
   - At AOS, spawns `rtl_fm` tuned to 137.x MHz and pipes audio to mpv.
   - Record raw audio/WAV optionally for later image decode by `noaa-apt`/SatDump.
   - The live audio is the "radio" experience; image decode is a bonus artifact.

5. **DVB-S2 FTA radio import.**
   - Import channels from tvheadend API or a channels.conf/m3u.
   - Present as stations with satellite/transponder metadata.
   - Playback uses existing mpv URL path.

### 5.2 Medium-effort ideas

6. **Pass scheduler / "tune at next pass".**
   - Queue a satellite frequency and auto-start the rtl_fm bridge at AOS.
   - Notification in log pane: "NOAA-19 pass in 03:12, max el 62 deg".

7. **Doppler display (and optional correction control).**
   - Show computed Doppler shift for a selected LEO sat.
   - For FM APT it's minor; for linear transponders it's important. If using external rig control, could integrate with `rigctld`/`gpredict`-style control later.

8. **SatNOGS observation browser.**
   - Query SatNOGS API for recent observations of a satellite.
   - Show metadata; offer to open/download observation audio where available.
   - Good "what did this satellite sound like?" discovery feature.

9. **Audio fingerprint / signal characterization panel.**
   - Show simple spectrum/waterfall from captured audio (not IQ) using FFT on PCM.
   - This fits the existing visualizer slot but with real signal content.

10. **"Signal postcard" capture.**
    - Save a short WAV clip + metadata (satellite, frequency, time, TLE, location) to `~/.config/blood-fm/captures/`.
    - Reproducible/shareable listening log.

### 5.3 Exploratory / long-term ideas

11. **Native lightweight demod (FM only) in Blood.**
    - Start with narrowband FM demod from IQ (RTL-SDR -> IQ -> FM demod -> PCM). This is the simplest useful demod and covers NOAA APT audio and amateur FM.
    - Requires C FFI or a very efficient Blood numeric path.

12. **Waterfall TUI widget.**
    - Render FFT bins as colored/ASCII rows in a pane (braille/half-block/truecolor). Cool, but needs real IQ or FFT data.

13. **APRS/telemetry side channel.**
    - Decode packet data and show text telemetry in the log pane (not audio). Complements satellite listening.

14. **Community station lists for "space".**
    - A versioned JSON catalog in-repo (like a mini Radio Browser) for vetted public streams/SDR presets/satellite frequencies.

### 5.4 Ideas to avoid

- **Do not** claim SiriusXM/XM or any encrypted service support.
- **Do not** embed transmit controls.
- **Do not** auto-connect to random public KiwiSDRs without clear user intent and rate limiting.
- **Do not** make native DSP the first milestone; bridge proven Linux tools first.
- **Do not** hardcode volatile satellite/frequency lists without a source/update path (satellites die, frequencies change).

---

## 6. Recommended roadmap

| Milestone | Deliverable | Depends on | User value |
|---|---|---|---|
| M0 | This discovery doc | none | shared understanding |
| M1 | Curated "Space Streams" catalog (normal URLs) | data only | immediate playable space audio |
| M2 | Generalize source model (`http_stream` + metadata) | small refactor in app/audio/radio_browser | foundation for non-Radio-Browser sources |
| M3 | External pipeline playback (`rtl_fm` -> mpv) | process pipe/FIFO handling | real local SDR listening |
| M4 | Satellite pass planner (TLE/SGP4) | math + HTTP fetch/cache | "when can I listen?" |
| M5 | DVB-S2 FTA import via tvheadend/channels.conf | parser/import | real satellite radio channels |
| M6 | SatNOGS/OpenWebRX catalog integration | API clients | discovery without hardware |
| M7 | Native DSP experiments (optional) | C FFI, DSP libs | self-contained SDR mode |

M1 and M2 can be done without any RF hardware and without new system dependencies. M3 is the first "real radio" milestone and should be treated as an optional capability with clear dependency checks.

---

## 7. Sources / references (for follow-up)

Standards/projects to consult during implementation (verify current status before building):

- Radio Browser API (existing): https://api.radio-browser.info/
- SatDump: https://www.satdump.org/ and https://github.com/SatDump/SatDump
- rtl-sdr tools: https://osmocom.org/projects/rtl-sdr/wiki
- SoapySDR: https://github.com/pothosware/SoapySDR/wiki
- SatNOGS Network/API: https://network.satnogs.org/ and https://network.satnogs.org/api/
- Celestrak TLEs: https://celestrak.org/
- KiwiSDR public list: http://kiwisdr.com/public/
- WebSDR list: http://websdr.org/
- OpenWebRX+: https://github.com/luarvique/openwebrx
- NOAA APT: https://www.noaasis.noaa.gov/POLAR/poes_overview.html (APT overview; verify exact page)
- LyngSat/KingOfSat (FTA channel listings): https://www.lyngsat.com/, https://en.kingofsat.net/
- tvheadend: https://tvheadend.org/

(Links are for planning; implementation should pin to specific tool versions/protocol expectations.)

---

## 8. Bottom line

Blood FM can absolutely grow into a "listen to space" player, but the right first step is **not** SiriusXM-style satellite radio. The realistic, open path is:

1. **play web-accessible space/public audio now** (zero new tech),
2. **orchestrate existing Linux SDR/DVB tools** (`rtl_fm`, SatDump, tvheadend) as optional bridges,
3. **add satellite awareness** (TLE/pass prediction, SatNOGS metadata),
4. consider native DSP only after the bridge model proves the UX.

This keeps Blood FM's architecture coherent: Blood FM stays the TUI/control plane and mpv remains the audio engine, while specialized radio tools handle RF demodulation where needed.

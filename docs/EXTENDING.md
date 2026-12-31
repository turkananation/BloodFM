# Extending

- **New API views/tags/countries**: add query builders in `src/radio_browser.blood`, then expose in `app`/key handling.
- **Real FFT visualizer**: feed normalized bins into `blood_fm.visualizer.inject_bins()` from a backend with PCM/spectrum access (GStreamer spectrum or mpv PCM tap).
- **Background fetch**: move Radio Browser calls to a scoped worker/channel so search/startup never blocks redraw.
- **More metadata**: extend mpv observed properties and render fields in `tui/render.blood`.
- **Themes/codenames**: keep codename in version string and README; palette constants live in `src/tui/theme.blood`.

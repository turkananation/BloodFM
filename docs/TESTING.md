# Testing

## Automated checks
```bash
blood check
blood build
./blood_fm --api-smoke
```

## Manual smoke
1. `./blood_fm --help` shows all commands/keys.
2. `./blood_fm` launches TUI.
3. `j/k` and arrows move selection; selection highlight stays visible when scrolling.
4. `Enter` plays a station (audio audible).
5. `n/p` next/previous works.
6. `f` favorites a station; `1` shows Favorites and plays selected favorite.
7. `2` shows Recent (playable).
8. `3/4/5/6` load Top/Countries/Languages/Tags; Enter opens selected browse item.
9. `/` search works; Esc cancels.
10. `+/-` and Space control system volume/mute (wpctl/pactl).
11. `z` toggles sleep timer.
12. `x` stops playback (TUI stays open). `q` quits and stops radio.
13. `./blood_fm --stop` stops background session.
14. Offline mode: with network unavailable, cached lists/stations load and UI shows `[OFFLINE]`; when network returns it auto-refreshes.

## Notes
- `blood test` discovery may not pick up this layout; use `blood check/build` + smoke commands.

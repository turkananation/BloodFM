# Blood FM — Bloodshot Promo Film

This folder contains a [Bloodshot](https://github.com/anomalyco/bloodshot) film source for the Blood FM project promo.

Bloodshot is a code-first film studio written in Blood (by anomalyco, the owners of the Blood language).

## Source

- `blood_fm.blood` — 2D promo title card / spectrum animation for **BLOOD FM (Aurora v0.1.0)**.

## Render (with Bloodshot installed)

```sh
# from a Bloodshot checkout
./scripts/bloodshot verify blood_fm
./scripts/bloodshot render blood_fm target/bloodfm.mp4
```

Or copy `blood_fm.blood` into a Bloodshot checkout's film source tree (per Bloodshot docs) and render with the Bloodshot launcher.

> Note: Bloodshot is early (`0.1.0`, targets Blood `0.0.23`). The film source here is provided as the project video source artifact.

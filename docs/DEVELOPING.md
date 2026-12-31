# Developing

## Build
```bash
blood check
blood test
blood build
```

## Run
```bash
./blood_fm --api-smoke
./blood_fm
```

## Project layout
See root README and `docs/ARCHITECTURE.md`.

## Coding notes
- Blood 0.0.28: no `use` imports; use fully qualified names.
- `let` bindings are mutable; params are read borrows unless `mut`/`move`.
- Handle linear resources explicitly (`terminal.Host`, mpv child fd/process).
- Keep terminal escape hazards sanitized before rendering untrusted station metadata.

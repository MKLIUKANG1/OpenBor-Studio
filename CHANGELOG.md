# Changelog

## Suite 1.1 — 2026-12-28

### Level Studio v2.0
- **Palette-key transparency**: palette entry 0 is read from the file (GIF global/local colour table, PNG PLTE) and keyed out; key modes palette / corner / manual, tolerance slider, "auto from frame" eyedropper.
- Checkerboard and flat preview backdrops to verify alpha; transparency also applied to panel / frontpanel / water.
- Animated **idle** playback on stage with per-frame delays and entity offset; silhouette fallback when art is missing.
- Terrain editor: wall height extrusion + `h` label + draggable height handle, hole quads, basemap ramps with corner handles.
- Levels browser (`data/levels`) and entity palette (`data/chars`) with search, thumbnails and entity scanning by file name / folder / `name` field.
- Click-to-select / click-again-to-deselect everywhere; all three columns scroll independently.

### Entity Studio v1.6
- Per-frame bbox / attack / platform overlay with auto-detected coordinate space, ATK readout chip, pan/zoom camera, onion skin, flip.

### Draw Studio v1.3
- Live `drawdot` / `drawline` / `drawbox` canvas, colour-format compatibility presets, `color_test.c` and 256-index palette diagnostics.

### Hub
- Launcher refreshed for v2.0, keyboard shortcuts 1/2/3, sound toggle, suite overview.

## Suite 1.0 — 2026-12-26
First public release: three single-file tools + hub page, README (EN/RU), MIT licence.
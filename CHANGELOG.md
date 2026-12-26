# Changelog

## Suite 1.0 — 2026-12-26

First public release of the OpenBOR Studio suite (three single-file tools + hub page).

### Draw Studio v1.3
- Visual editor for `drawdot` / `drawline` / `drawbox` on pixel-exact OpenBOR canvases.
- Live script with color cache, comments, wrapper; export `.c` as `update.c` when function is `main`.
- Color-format compatibility: rgbcolor / 0xRRGGBB / decimal / arithmetic / palette index, box argument order, Z toggle, outline-as-4-box.
- Diagnostics: `color_test.c` (7 variant rows) and `palette_test.c` (256-index viewer); palette map color → index.

### Level Studio v1.1
- `levels.txt` stage timeline by scroll position (`at`), wave chips, wait gates, top-down X/Z map.
- Lossless parser/serializer for header commands and object blocks; `levels.txt` set editor.
- Data-folder loading: stage preview with real background / tiled panels / frontpanel, materials thumbnails, missing-image warnings.

### Entity Studio v1.6
- Entity browser over the loaded `data/` folder with search and one-click load.
- Header constructor (7 categories), animation/frame editor, models.txt line generator.
- Sprite player with per-frame `bbox / attack / platform` overlay, auto-detected box coordinate space, pan/zoom camera, onion skin, flip.
- Validator with create-missing-animation fixes; lossless round-trip.

### Hub
- `index.html` launcher with keyboard shortcuts 1/2/3 and suite overview.
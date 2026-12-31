# Changelog

## Suite 1.3 — 2026-12-31

### Level Studio v2.1 — enemy wave editor
- **Wave formations:** create enemy spawn batches with depth spread, X-row or V formation; choose Z range and formation spacing.
- **Z-depth Timeline lanes:** enemy tracks are grouped into back / middle / front bands derived from each spawn's `coords z`.
- **Wave batch selection:** selecting a Timeline event selects all blocks at the same `at` time; drag the full batch to move the sequence.
- **Wave duplication and timing:** duplicate a selected batch with a configurable time offset, or shift it earlier / later.
- **Direct stage manipulation:** group movement for spawns, waits, terrain and player start markers; corner resizing for wall / hole / basemap geometry.

### Hub
- Level Studio card and latest-update panel now describe v2.1 wave editing in Russian and English.


## Suite 1.2 — 2026-12-29

### Entity Studio v2.0
- **Per-frame attack resolution** matching the engine: an `attack` line is consumed by the next `frame`. Added an `inherited` inspection mode for comparison.
- Validator now lists **which frames carry the hit** instead of falsely reporting "no attack"; warns only when zero frames have one. New OK-level report for partial coverage and info for all-frame coverage.
- **Hit-window strip**: one cell per frame, red = attack active, amber edge = motion impulse, click to select.
- **Flight editor**: `jumpframe {frame} {x} {y} {z}`, `@cmd dasher {x} {y} {z}`, `velocity`, with hop / jump / launch presets.
- **Motion simulation** with adjustable gravity, trajectory trail, jump/land markers and a **Y / X / Z graph** overlaid with attack windows and a playhead.
- Frame inspector writes back to the exact governing line; "attack here" / "jumpframe here" insert commands before the selected frame.
- Frame rows are drag-reorderable and carry their whole command block, so hits never slide onto a neighbour.
- Palette-key transparency for sprites, animated silhouette fallback, entity browser with type filter and sorting.

### Level Studio v2.0
- Palette entry 0 keyed out (GIF colour tables, PNG PLTE); key modes palette / corner / manual, tolerance, auto-from-frame, checkerboard backdrop.
- Animated idle playback with entity offsets; terrain wall height extrusion + handle, hole quads, basemap ramps.
- Levels browser (`data/levels`) and entity palette (`data/chars`); click-to-select / click-again-to-deselect; independent scrolling columns.

### Asset Studio v1.0 (new)
- Repository artwork generator: 1280×640 social banner plus three 1280×800 tool illustrations.
- Four themes, live accent colours, aurora / grain / scanline / grid controls, three layouts, built-in 5×7 pixel font.
- Export SVG, PNG ×1 / ×2, batch export and a dependency-free ZIP writer; ready README Markdown snippet.

### Hub
- Fourth cabinet added, RU / EN switch, sound toggle, keys 1–4, refreshed copy for v2.0 tools.

## Suite 1.1 — 2026-12-28
Level Studio v2.0 preview (transparency, terrain, browsers), Entity v1.6, Draw v1.3, hub refresh.

## Suite 1.0 — 2026-12-26
First public release: three single-file tools + hub page, README (EN/RU), MIT licence.
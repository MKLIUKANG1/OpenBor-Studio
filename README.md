# OpenBOR Studio

> Draw your HUD with the mouse. Build your level with living sprites. Tune every attack frame and every jump. Copy the script. Done.

[![Live suite](https://img.shields.io/badge/demo-live-27d7f5?style=flat-square)](https://mkliukang1.github.io/OpenBor-Studio/)
[![License: MIT](https://img.shields.io/badge/license-MIT-3dff9a?style=flat-square)](LICENSE)
[![Single file](https://img.shields.io/badge/each%20tool-one%20HTML-ffb320?style=flat-square)]()
[![No dependencies](https://img.shields.io/badge/dependencies-none-ff2e97?style=flat-square)]()
[![Made for OpenBOR](https://img.shields.io/badge/made%20for-OpenBOR-ff3b52?style=flat-square)](https://www.chronocrash.com/)

**OpenBOR Studio** is a suite of four free, single-file browser tools for [OpenBOR](https://github.com/DCurrent/openbor) modding. No install, no build step, no server: open one HTML file (or the GitHub Pages site) and work. Interface: **Русский** and **English**.

<p align="center"><img src="docs/banner.svg" alt="OpenBOR Studio" width="100%"></p>

| Tool | Opens at | What it does |
|---|---|---|
| **Draw Studio** v1.3 | [`/draw/`](./draw/index.html) | Pixel-exact canvas for `drawbox` / `drawline` / `drawdot`; live script; colour-format diagnostics; palette map |
| **Level Studio** v2.1 | [`/level/`](./level/index.html) | Level browser, living sprites, direct stage editing, enemy wave formations, Z-depth timeline lanes, wave copy / move, terrain handles, top-down map, validator |
| **Entity Studio** v2.0 | [`/entity/`](./entity/index.html) | Per-frame attack resolution, jumpframe / `@cmd dasher` flight simulation with Y/X/Z graph, hit-window strip, sprite player, header constructor, validator |
| **Asset Studio** v1.0 | [`/assets/`](./assets/index.html) | Repository artwork: 1280×640 social banner + tool illustrations, themes, pixel font, SVG / PNG ×2 / ZIP export, README snippet |

| Draw Studio | Level Studio | Entity Studio |
|---|---|---|
| [![Draw](docs/draw-studio.svg)](draw/) | [![Level](docs/level-studio.svg)](level/) | [![Entity](docs/entity-studio.svg)](entity/) |

## Quick start

1. Open the [live suite](https://mkliukang1.github.io/OpenBor-Studio/) — or clone and open `index.html` locally (everything works from `file://`).
2. Pick a tool. Each starts with a seeded demo so it is useful immediately.
3. Press **Load data folder** and choose your mod root or its `data/` directory. Files are indexed **in browser memory only**; nothing is uploaded.
4. Edit visually, then **Copy** or **Download** the generated text straight into your mod.

## Entity Studio — what changed in v2.0

- **Attack is per frame, not per animation.** In the engine an `attack` line is consumed by the *next* `frame`, so a hit written before frame 3 belongs to frame 3 only. The editor resolves this exactly and offers an `inherited` inspection mode for comparison.
- **No more false “no attack”.** The validator reports *which frames carry the hit* (`attack on frames 3, 4 of 5`) instead of claiming the animation has none. A warning appears only when not a single frame has an attack.
- **Hit-window strip.** A cell per frame under the frame list: red = attack active, amber edge = motion impulse, click to jump to that frame.
- **Flight along X / Y / Z.** `jumpframe {frame} {x} {y} {z}`, `@cmd dasher {x} {y} {z}` and `velocity` are integrated with adjustable gravity. The preview draws the trajectory, jump/land marks and a Y/X/Z graph with attack windows; presets give hop / jump / launch heights.
- **Frame-safe reordering.** Dragging a frame row carries its whole command block, so attacks and impulses never slide onto a neighbouring frame.

## Level Studio — what changed in v2.1

- **Enemy wave builder.** Create a batch of spawns by enemy name, count and time. Choose depth spread, horizontal row or V formation and set the Z range / spacing.
- **Z-depth Timeline lanes.** Spawn tracks are split into back, middle and front depth bands from each entity's `coords z` value.
- **Whole-wave editing.** Clicking a Timeline event selects all event blocks that share the same `at` value. Drag the selection to move the batch together.
- **Duplicate and shift waves.** Copy the selected time batch with a configurable offset, or move it earlier / later using the wave controls.
- **Direct stage editing.** Move selected spawns, waits, player start markers and terrain objects on the stage. Selected `basemap`, `wall` and `hole` terrain exposes corner handles; wall height keeps its separate handle.

## Level Studio — what changed in v2.0

- **Real transparency.** The file's **palette entry 0** is read (GIF global/local colour table, PNG `PLTE`) and keyed out — exactly like the engine. Key mode: palette / corner / manual colour, tolerance slider, "auto from frame" eyedropper, checkerboard backdrop to verify the alpha.
- **Living sprites.** Idle animation plays on the stage at the entity's own frame delays, positioned by its `offset`.
- **Terrain.** `wall` slabs are extruded by `alt` and labelled `h`; drag the round handle to change height. `hole` quads and `basemap` ramps are drag-editable with corner handles.
- **Browsers.** `data/levels/*.txt` becomes a clickable level list; every entity `.txt` under `data/chars/` is scanned for `name`, `idle` frames, delays and `offset`.

## Where the output goes in OpenBOR

- **Draw Studio** targets `data/scripts/update.c`: keep the wrapper on and the function named `main`, and the downloaded file is a ready per-frame script. Builds disagree about colour formats, so the tool ships a 7-row `color_test.c` diagnostic and a 256-index palette viewer.
- **Level Studio** reads and writes stage files losslessly: header commands, `spawn/wait/group/load/music … at` blocks, comments and unknown keys are preserved byte-for-byte. The `levels.txt` tab edits set lists (`set / z / file / scene / next`).
- **Entity Studio** follows the legacy entity format: header + `anim` blocks, with `attack` inserted before the frame it should hit and `jumpframe` / `@cmd` written where the engine expects them.

## Shared principles

- **Lossless round-trip.** Comments, blank lines and unknown engine keys survive; only fields you touch are rewritten. The alpha key is display-only — image files are never modified.
- **Diagnostics over guesses.** Where builds disagree (colour formats, argument orders, box coordinate spaces), each tool generates a test script or auto-detects the convention.
- **Private & offline.** Your mod folder never leaves the machine; autosave lives in `localStorage`; export `.json` projects for real backups.
- **Zero dependencies.** Vanilla JS + Canvas 2D in one HTML file per tool. The only network request is the web-font stylesheet, with system-font fallback offline.

## Repository artwork

`docs/` is generated by **Asset Studio**: open it, pick a theme, press **Download all · ZIP** and drop the archive contents into `docs/`. Sources are SVG (editable vector), PNG ×2 is rendered from the same SVG for GitHub's social preview.

## Limitations (honest list)

- Draw Studio handles primitives only — no `drawsprite` / `drawstring` layout.
- Level Studio draws the first frame of animated GIFs; neon/screen panel layers and water warping are not simulated. Sprite animation uses up to 32 idle frames.
- Entity Studio's flight simulation is a visual model for judging height and reach, not the exact OpenBOR physics; `@cmd` functions other than dasher-like ones are kept verbatim and shown as events.
- Reference syntax follows the legacy manual (OpenBOR v3, ≤ build 6391); v4 differs in places, and unknown keys are kept verbatim on purpose.

## Contributing

Issues and PRs welcome — especially build-specific colour formats, argument orders, box coordinate conventions and `@cmd` motion helpers. A screenshot plus the diagnostic output is usually enough to add a preset.

## License

[MIT](LICENSE) — free to use, share and bundle with your mod toolchain. Credit appreciated.

## Credits

Made by **MKLIUKANG1**. Not affiliated with the OpenBOR development team — thanks to them and to the ChronoCrash community for keeping the engine alive.

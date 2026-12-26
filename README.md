# OpenBOR Studio
![Главный экран](Screen/main.png)
> Draw your HUD with the mouse. Lay out your stage on a timeline. Tune your fighter frame by frame. Copy the script. Done.

[![Live suite](https://img.shields.io/badge/demo-live-27d7f5?style=flat-square)](https://mkliukang1.github.io/OpenBor-Studio/)
[![License: MIT](https://img.shields.io/badge/license-MIT-3dff9a?style=flat-square)](LICENSE)
[![Single file](https://img.shields.io/badge/each%20tool-one%20HTML-ffb320?style=flat-square)]()
[![No dependencies](https://img.shields.io/badge/dependencies-none-ff2e97?style=flat-square)]()
[![Made for OpenBOR](https://img.shields.io/badge/made%20for-OpenBOR-ff3b52?style=flat-square)](https://www.chronocrash.com/)

**OpenBOR Studio** is a suite of three free, single-file browser tools for [OpenBOR](https://github.com/DCurrent/openbor) modding. No install, no build step, no server: open one HTML file (or the GitHub Pages site) and work. Interface languages: **English (default), Русский, 中文, Español, Português**.

| Tool | Opens at | What it does |
|---|---|---|
| **Draw Studio** | [`/draw/`](./draw/index.html) | Pixel-exact canvas for `drawbox` / `drawline` / `drawdot`; live OpenBOR script; color-format diagnostics; palette map |
| **Level Studio** | [`/level/`](./level/index.html) | `levels.txt` timeline: spawn waves, wait gates, music cues, top-down X/Z map, stage preview from your `data/` |
| **Entity Studio** | [`/entity/`](./entity/index.html) | Entity browser for your `data/`, header constructor, animation/frame editor, per-frame bbox/attack preview, validator |

<!-- Add docs/suite.png and uncomment:
<p align="center"><img src="docs/suite.png" alt="OpenBOR Studio" width="960"></p>
-->

## Quick start

1. Open the [live suite](https://mkliukang1.github.io/OpenBor-Studio/) — or clone and open `index.html` locally (everything works from `file://`).
2. Pick a tool. Each one starts with a seeded demo so it is useful immediately.
3. Press **Load data folder** (Level/Entity Studio) and choose your mod root or its `data/` directory. The tools index every file **in browser memory only** and resolve sprite/background paths from it. Nothing is uploaded.
4. Edit visually, then **Copy** or **Download** the generated text straight into your mod.

## Where the output goes in OpenBOR

- **Draw Studio** targets `data/scripts/update.c`: keep the wrapper on and the function named `main`, and the downloaded file is a ready per-frame script. Different builds take color differently (palette index vs packed RGB, argument order), so the tool ships a 7-row `color_test.c` diagnostic and a 256-index palette viewer.
- **Level Studio** reads and writes stage files losslessly: header commands, `spawn/wait/group/load/music … at` blocks, comments and unknown keys are preserved byte-for-byte. The `levels.txt` tab edits set lists (`set / z / file / scene / next`).
- **Entity Studio** follows the legacy entity format (`name/type/health/bbox…` + `anim` blocks). `bbox`/`attack` are sprite-image coordinates; the preview subtracts `offset` and auto-detects mods that author `attack` offset-relative instead, so the red box always lands where the hit actually is.

## Shared principles

- **Lossless round-trip.** Comments, blank lines and unknown engine keys survive; only fields you touch are rewritten.
- **Diagnostics over guesses.** Where OpenBOR builds disagree (color formats, argument orders, box coordinate spaces), each tool generates a test script or auto-detects the convention instead of hardcoding one.
- **Private & offline.** Your mod folder never leaves the machine; autosave lives in `localStorage`; export `.json` projects for real backups.
- **Zero dependencies.** Vanilla JS + Canvas 2D in one HTML file per tool. The only network request is the web-font stylesheet, with system-font fallback offline.

## Limitations (honest list)

- Draw Studio handles primitives only — no `drawsprite` / `drawstring` layout.
- Level Studio preview draws the first frame of animated GIFs; neon/screen panel layers and water warping are not simulated.
- Entity Studio does not parse `models.txt` or your sprite sheets, so names/paths are not cross-checked against real files; required-animation checks are a heuristic.
- Reference syntax follows the legacy manual (OpenBOR v3, ≤ build 6391); v4 differs in places, and unknown keys are kept verbatim on purpose.

## Contributing

Issues and PRs welcome — especially build-specific color formats, argument orders and box coordinate conventions. A screenshot of your entity/level file plus the diagnostic output is usually enough to add a preset.

## License

[MIT](LICENSE) — free to use, share and bundle with your mod toolchain. Credit appreciated.

## Credits

Made by **MKLIUKANG1**. Not affiliated with the OpenBOR development team — thanks to them and to the ChronoCrash community for keeping the engine alive.

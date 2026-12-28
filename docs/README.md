# Brand assets

Vector sources for the README and GitHub social preview.

| File | Size | Use |
|---|---|---|
| `banner.svg` | 1280×640 | GitHub → Settings → Social preview (export PNG ×2) |
| `draw-studio.svg` | 1280×800 | README table cell |
| `level-studio.svg` | 1280×800 | README table cell |
| `entity-studio.svg` | 1280×800 | README table cell |

Regenerate any file with `assets/index.html`: every control is live, exports are
SVG (vector, editable) or PNG ×1 / ×2 rendered from the same SVG.

The UI illustrations are vector reconstructions of the real tools, not browser
captures — swap them for screenshots any time by keeping the same file names.

## Embed

```markdown
<p align="center">
  <img src="docs/banner.svg" alt="OpenBOR Studio" width="100%">
</p>

| Draw Studio | Level Studio | Entity Studio |
|---|---|---|
| [![Draw](docs/draw-studio.svg)](draw/) | [![Level](docs/level-studio.svg)](level/) | [![Entity](docs/entity-studio.svg)](entity/) |
```

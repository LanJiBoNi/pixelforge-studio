# PIXELFORGE · 16-BIT PIXEL STUDIO

A single-file pixel art workstation that runs in any browser. No build step, no framework, no dependencies — open `index.html` and start drawing.

Built around a pixel-art design system: slate `#111217`, charcoal `#1A1C24`, crisp white `#F2F4F8`, studio amber `#F59E0B`, onion mint `#34D399`, hairline `#2A2E3B`; Space Grotesk / Inter / JetBrains Mono; 4 / 6 / 8 px radii.

## Features

- **8 tools** — pencil, eraser, bucket fill, line, rect, ellipse, color picker, pan. Brush sizes 1–4 px. Mirror X / Y symmetry drawing.
- **Zoomable canvas** with integer zoom steps (2×–20× plus FIT), nearest-neighbour rendering, per-cell pixel grid and 8-cell major grid, amber live cursor cell, `X:Y` readout.
- **Multi-frame animation** — 8 frames × 3 layers out of the box, frame thumbnails, duplicate / insert / delete, FPS 2–24, onion skin (previous frame amber, next frame mint).
- **Live preview** — plays in real time at the chosen FPS, dark / checker / light background, 2× / 3× preview zoom.
- **Layers** — reorder, rename (double-click), toggle visibility, per-layer opacity.
- **Undo / redo** — 30 steps, full-document snapshots.
- **Export** — spritesheet PNG (all frames stitched horizontally), current-frame PNG, palette JSON, and a ready-to-paste `steps()` CSS animation snippet.
- **Retro chip sound** — optional WebAudio blips, no audio files.
- **Responsive** — 1440×900 four-zone desktop layout; at ≤900 px it becomes a touch canvas plus frames / preview / layers / export tabs.

## Import any image as pixels

Drop an image anywhere on the page, or hit the **IMPORT** button in the toolbar (or paste nothing — the dialog also has a file picker).

- Accepts **any resolution and any aspect ratio** (PNG, JPG, WEBP, GIF — anything the browser can decode).
- Progressive halving downscale (repeated 2× box reduction, then a high-quality final resample) so a 4000 px photo does not alias into noise when it is reduced to 64 px.
- **Size**: `AUTO` fits the longest side to the canvas, or pick 16 / 32 / 48 target pixels. Aspect ratio is always preserved.
- **Color**: `TRUE RGB` keeps every color, `PICO-8` snaps each pixel to the nearest of the 16 classic arcade colors.
- **Cutoff**: alpha threshold (0–128) decides which near-transparent pixels get dropped, useful for cut-out PNGs.
- Preview is drawn at integer zoom with `imageSmoothingEnabled = false`, so what you see is exactly the pixel grid you will get.
- **PLACE ON CANVAS** replaces the active layer of the current frame (undoable). **NEW FRAME** inserts a fresh frame right after the current one and places the image there.

A 977 × 513 photo becomes a 64 × 34 pixel block; a 640 × 960 cut-out becomes 43 × 64, transparency preserved.

## Keyboard

| Key | Action |
| --- | --- |
| `B` `E` `G` `L` `R` `O` `I` `H` | pencil / eraser / fill / line / rect / ellipse / picker / pan |
| `[` `]` | brush size |
| `←` `→` | previous / next frame |
| `Delete` | delete current frame |
| `Ctrl/Cmd + Z`, `Shift + Ctrl/Cmd + Z` | undo / redo |
| `Ctrl/Cmd + E` | export dialog |
| `Space` (hold) | temporary pan |

## Run it

```bash
git clone <this repo>
cd pixelforge-studio
# then just open index.html — file:// works, nothing is fetched cross-origin
```

On macOS: `open index.html` · On Windows: `start index.html` · Or drop the folder on any static host / GitHub Pages.

Fonts are loaded from the `miaoda.feishu.cn` self-hosted Google-Fonts mirror, with full system fallback stacks, so the page still renders if the font CDN is unreachable.

## Implementation notes

- Native JS in one `<script>` block, state in a single plain object, rendering via Canvas2D — no React, no bundler.
- Document model: `frames[f].bufs[layer]` is a `Uint8ClampedArray(w * h * 4)`, composited bottom-up with source-over alpha at render time. Layer opacity and visibility are applied during composite, so toggling them never destroys pixels.
- Onion skin renders the neighbouring frames into an offscreen buffer and tints them with `source-in` before drawing at low alpha.
- Every pixel write goes through `wpx()` / `fillR()`, so mirror symmetry and brush size are handled in one place.
- The demo sprite is hand-placed pixel art (a 16×16 robot drawn at 3× with a 4-frame bob and a blink on frame 3), not an embedded image.

## License

MIT — see [LICENSE](LICENSE).

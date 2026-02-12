# Asset Generation Order — Hampi Diorama

## Pipeline Overview

Each stage builds on the previous. Use accepted images as `--sref` (style reference) or image prompts to maintain visual consistency across generations.

**Generator:** Midjourney (v6.1+)
**Default output:** 4-variation grid per prompt (Midjourney default)
**Workflow:** Generate grid → user picks best → upscale winner → proceed to next stage

```
Stage 0: Style Anchor (1 grid → pick 1)
   ↓ use as --sref ↓
Stage 1: Background Terrain (1 grid → pick 1, --ar 16:9)
   ↓ use both as reference ↓
Stage 2: Landmarks (5 grids → pick 1 each)
   → 2a: Virupaksha Temple (largest, generate first — sets the scale)
   → 2b: Stone Chariot
   → 2c: Lotus Mahal
   → 2d: Stepped Tank
   → 2e: Elephant Stables
   ↓ use all as reference ↓
Stage 3: Atmosphere & UI (optional, time permitting)
   → 3a: Palm trees, banana grove, ruins, tiny figures
   → 3b: Info panel frame, title banner
```

## Post-Processing Workflow

Midjourney does NOT produce transparent PNGs. For every landmark and prop sprite:

1. **Generate** on Midjourney (outputs opaque image)
2. **Upscale** the winning variation (U1–U4)
3. **Remove background** using remove.bg, Photoshop, or a background-removal model
4. **Color-match** to the background terrain (sample warm tones, compare)
5. **Resize** to target dimensions for the diorama
6. **Test composite** — place on background, verify scale and angle

## Total Assets Needed

### Minimum Viable (get the diorama working):
| # | Asset | File | Aspect Ratio |
|---|-------|------|-------------|
| 1 | Style anchor | reference/style-anchor.png | 16:9 |
| 2 | Background terrain | background.png | 16:9 |
| 3 | Virupaksha Temple | landmarks/virupaksha.png | ~7:8 |
| 4 | Stone Chariot | landmarks/stone-chariot.png | ~5:4 |
| 5 | Lotus Mahal | landmarks/lotus-mahal.png | ~1:1 |
| 6 | Stepped Tank | landmarks/stepped-tank.png | ~4:3 |
| 7 | Elephant Stables | landmarks/elephant-stables.png | ~16:9 |

**= 7 grids to generate (7 picks) for the core diorama**

### Nice-to-have (polish):
| # | Asset | File | Aspect Ratio |
|---|-------|------|-------------|
| 8 | Palm trees | atmosphere/palm-trees.png | ~3:5 |
| 9 | Banana grove | atmosphere/banana-grove.png | ~4:5 |
| 10 | Scattered ruins | atmosphere/ruins.png | ~3:2 |
| 11 | Tiny merchant figures | atmosphere/merchants.png | ~5:4 |
| 12 | Info panel frame | ui/info-panel.png | ~4:3 |
| 13 | Title banner | ui/title-banner.png | ~4:1 |

## Midjourney Parameters Quick Reference

| Parameter | Usage |
|-----------|-------|
| `--ar W:H` | Aspect ratio |
| `--sref URL` | Style reference (attach accepted style anchor) |
| `--sw 100` | Style weight (default 100, raise for stronger match) |
| `--style raw` | Less Midjourney stylization, more literal |
| `--v 6.1` | Version (use latest) |
| `--no text, words, letters` | Prevent text artifacts |

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Interactive isometric diorama of Hampi (capital of the Vijayanagara Empire, c. 1500 CE) built with Phaser 3. Single-page HTML game with AI-generated assets (Midjourney). No build system — open `index.html` directly in a browser.

## Running

Open `index.html` in any modern browser. No build step, no package manager, no compilation.

To serve locally (for proper asset loading):
```
python3 -m http.server 8000
```

## Architecture

Everything lives in `index.html` (~1,067 lines). Three Phaser scenes handle all game logic:

- **BootScene** — Asset loading with progress bar. Gracefully falls back to procedural placeholders if images fail to load.
- **DioramaScene** — Core rendering and interaction. Creates the world (1920x720 scrollable within 1280x720 viewport), places 5 interactive landmarks, handles camera panning (auto, mouse-edge, and tween-to-landmark), time-of-day color cycling, and ambient effects (dust particles, god rays, vignette).
- **UIScene** — Overlay layer for title banner, tooltips on hover, sliding info panel on landmark click, and time-of-day label. Listens for events emitted by DioramaScene.

## Key Data Structure

Landmarks are defined as an array of objects with normalized positions (`x`/`y` as 0–1), display dimensions, color pair, and content (description, historical fact, detail lines). Adding a new landmark means adding an entry to this array and optionally an asset in `assets/landmarks/`.

## Fallback Strategy

Every visual element has a procedural fallback — if an image asset fails to load, the game draws architectural shapes (gopuram tiers, wheel spokes, domes, etc.) using Phaser Graphics. The game is fully playable without any image files.

## Asset Pipeline

`prompts/` documents the Midjourney generation workflow. `GENERATION-ORDER.md` is the master pipeline reference. Assets flow: style anchor → background terrain → landmark sprites → atmosphere/UI. All use `--sref` for style consistency. Post-processing: background removal, color matching, resize, composite test.

## Generated Assets (13 total)

All assets generated via Google Gemini (media-pipeline CLI) using Midjourney-structured prompts. Each asset was generated as a 2x2 grid of 4 variations, best pick manually selected and cropped. Grid originals stored in `grids/`.

### Stage 0: Style Anchor
| File | Size | Description |
|------|------|-------------|
| `assets/reference/style-anchor.png` | 512x512 | Isometric diorama concept — bustling bazaar with gopurams, boulders, market stalls. Sets the visual style for all subsequent assets. |

### Stage 1: Background Terrain
| File | Size | Description |
|------|------|-------------|
| `assets/background.png` | 688x384 | Rocky Hampi landscape with 5 empty building platforms, Tungabhadra river, boulders, red laterite soil, vegetation. 16:9 aspect ratio. |

### Stage 2: Landmarks (5 buildings on green chroma key background)
| File | Size | Description |
|------|------|-------------|
| `assets/landmarks/virupaksha.png` | 448x600 | Virupaksha Temple — towering 9-story Dravidian gopuram with walled compound. Tallest structure. |
| `assets/landmarks/stone-chariot.png` | 600x448 | Stone Chariot — ornate granite shrine with carved wheels and horse sculpture. |
| `assets/landmarks/lotus-mahal.png` | 512x512 | Lotus Mahal — Indo-Islamic palace pavilion with golden lotus-bud domes. |
| `assets/landmarks/stepped-tank.png` | 600x448 | Stepped Tank (Pushkarini) — sunken water tank with geometric concentric steps and corner mandapas. |
| `assets/landmarks/elephant-stables.png` | 688x384 | Elephant Stables — long building with varied domed chambers and pointed arches. |

### Stage 3A: Atmosphere Props (on green chroma key background)
| File | Size | Description |
|------|------|-------------|
| `assets/atmosphere/palm-trees.png` | 448x600 | Cluster of 2-3 coconut palms with coconuts and grassy base. |
| `assets/atmosphere/banana-grove.png` | 600x448 | Banana plants with hanging bunches and golden light rays. |
| `assets/atmosphere/scattered-ruins.png` | 632x424 | Broken carved pillars, fallen relief panel, stone fragments. |
| `assets/atmosphere/merchants.png` | 600x448 | Market stall with pottery/spices and 2 merchant figures. |

### Stage 3B: UI Elements (on green chroma key background)
| File | Size | Description |
|------|------|-------------|
| `assets/ui/info-panel.png` | 600x448 | Stone frame with lion pillars, garland detail, elephant base, dark interior for text. |
| `assets/ui/title-banner.png` | 688x384 | "Kingdom of Vijayanagara" banner with Gandaberunda eagle emblem. |

### Visual Consistency
- All assets: isometric ~30° viewing angle, viewer from lower-left toward upper-right
- All assets: front face + right side visible, golden hour lighting from upper-left at ~45°
- Landmarks/props: solid bright green (#00FF00) background for chroma key removal
- Color palette: warm granite grey-brown, golden sandstone, tropical green, warm teal water

## Coordinates & Rendering

- World: 1920x720, Viewport: 1280x720
- Isometric ~30° viewing angle, depth sorted by Y-coordinate
- Time-of-day cycles through 6 color presets with interpolation
- Camera auto-pans with sinusoidal easing; clicking a landmark tweens camera to it

## Dependencies

- Phaser 3.80.1 (CDN)
- Google Fonts: Cinzel (titles), Cormorant Garamond (body text)

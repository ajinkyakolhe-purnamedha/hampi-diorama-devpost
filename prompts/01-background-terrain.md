# Stage 1: Background Terrain — Rocky Hampi Landscape

**Pipeline position:** Stage 1 of 4 (after Style Anchor)
**Midjourney reference:** Use style anchor as `--sref`
**Output:** `assets/background.png` (16:9 aspect ratio)
**Midjourney grid:** 4 variations → pick the best one

---

## Prompt

```
[PASTE STYLE BLOCK]

Isometric game background for an HD diorama. Isometric ~30 degree viewing angle, viewer looking from lower-left toward upper-right.

Scene: The rocky terrain of Hampi, capital of the Vijayanagara Empire, 1500 CE. This is the BASE TERRAIN only — buildings will be placed on top as separate sprites.

THE TERRAIN:
- Massive rounded granite boulders scattered across the landscape — Hampi's most distinctive feature. Giant prehistoric rock formations, some naturally stacked on top of each other.
- Rocky ground with patches of red laterite soil between boulders.
- Stone-paved pathways connecting open areas.
- The Tungabhadra river flowing across the upper-right background.
- Lush tropical vegetation: palm trees, banana plants, flowering bushes growing between and around the boulders.
- Small stepped ghats (stone stairs) leading down to the river.

LAYOUT — 5 clear open platforms where buildings will be placed later:
- Back-center: largest open area with flat warm sandstone ground (for main temple)
- Mid-left: a sunken rectangular depression with stone-lined edges, visible stepped sides descending inward (for stepped water tank)
- Mid-right: flat elevated clearing with smooth stone paving (for palace pavilion)
- Front-center: prominent rocky platform with prepared flat stone surface (for chariot shrine)
- Front-right: long flat stone-paved area, wider than it is deep (for stables)

All 5 platforms have flat, consistent warm sandstone surfaces ready to receive building sprites. The mid-left platform specifically has a visible rectangular recess with stone-stepped edges.

CRITICAL: Leave all 5 building areas EMPTY — no structures, just prepared ground. DO include boulders, vegetation, paths, and river AROUND these areas. DO NOT include any buildings, temples, or man-made structures.

Golden hour sun from upper-left at ~45 degrees. Long warm shadows cast lower-right. Rich amber light on the boulders. River catches golden reflections. Atmospheric haze on distant elements.

--ar 16:9 --sref [style-anchor-URL] --sw 100 --style raw --v 6.1 --no text, words, letters, watermark, buildings, temples, structures
```

---

## Selection Criteria

1. The 5 building platforms are clearly visible and empty
2. The mid-left platform shows a visible sunken rectangular recess (for the stepped tank)
3. Giant Hampi boulders are the dominant landscape feature
4. River visible in background adding depth
5. Golden hour lighting is warm and cinematic, shadows fall lower-right
6. Platform ground surfaces are flat warm sandstone — clean base for compositing sprites
7. Enough visual interest in terrain alone — this should look beautiful even without buildings

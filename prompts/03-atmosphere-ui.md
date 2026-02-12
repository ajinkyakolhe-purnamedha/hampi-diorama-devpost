# Stage 3: Atmosphere Props & UI Elements

**Pipeline position:** Stage 3 of 4 (after Landmarks)
**Midjourney reference:** Use style anchor as `--sref`, attach background + 1–2 landmarks as image prompts
**Output:** `assets/atmosphere/*.png` and `assets/ui/*.png`
**Midjourney grid:** 4 variations per prompt → pick the best one each

---

## 3A: Atmospheric Props (Optional — enhance the scene)

These are small decorative elements placed around the scene to add life.
Only generate these if time permits — the diorama works without them.
All props: generate on solid bright green (#00FF00) background for easy removal.

---

### palm-trees.png (cluster of 2-3 trees)

```
[PASTE STYLE BLOCK]

A small cluster of 2-3 tall palm trees (coconut palms or palmyra palms), viewed from isometric ~30 degree angle, viewer looking from lower-left toward upper-right. Front and right side visible. Tropical, lush, with detailed fronds catching golden hour light from upper-left at ~45 degrees. The trunks are slightly curved. Solid bright green (#00FF00) background for easy removal.

--ar 3:5 --sref [style-anchor-URL] --sw 100 --style raw --v 6.1 --no text, words, letters, watermark
```

---

### banana-grove.png

```
[PASTE STYLE BLOCK]

A small cluster of banana plants with large broad leaves. Tropical, lush green with golden light filtering through the leaves. Isometric ~30 degree viewing angle, viewer looking from lower-left toward upper-right. Front and right side visible. Warm golden hour lighting from upper-left at ~45 degrees. Solid bright green (#00FF00) background for easy removal.

--ar 4:5 --sref [style-anchor-URL] --sw 100 --style raw --v 6.1 --no text, words, letters, watermark
```

---

### scattered-ruins.png (small broken pillars)

```
[PASTE STYLE BLOCK]

A few scattered carved stone pillars and architectural fragments — broken columns, a fallen carved panel, scattered carved stones. Grey granite matching the warm Hampi monument tones. Suggests the vast ruins surrounding the main monuments. Isometric ~30 degree viewing angle, viewer looking from lower-left toward upper-right. Front and right side visible. Golden hour lighting from upper-left at ~45 degrees. Solid bright green (#00FF00) background for easy removal.

--ar 3:2 --sref [style-anchor-URL] --sw 100 --style raw --v 6.1 --no text, words, letters, watermark
```

---

### merchant-figures.png (tiny distant people)

```
[PASTE STYLE BLOCK]

A tiny group of 3-4 human figures seen from far away in isometric ~30 degree view, viewer looking from lower-left toward upper-right. Medieval Indian clothing — draped garments, turbans. They are very small (suggesting the monumental scale of surrounding architecture). Standing near a market stall or walking with goods. Warm golden hour lighting from upper-left at ~45 degrees. Solid bright green (#00FF00) background for easy removal.

--ar 5:4 --sref [style-anchor-URL] --sw 100 --style raw --v 6.1 --no text, words, letters, watermark
```

---

## 3B: UI Elements

These are flat, front-facing UI elements (NOT isometric). Still use the style anchor's color palette.

---

### info-panel-bg.png

```
[PASTE STYLE BLOCK]

A decorative panel frame for a game UI overlay, inspired by Vijayanagara carved stone borders. Rectangular panel with ornate borders featuring:
- Carved lotus motifs along the top
- Twisted stone pillar designs on the sides
- A stepped base with elephant motifs
- The interior is a semi-transparent warm dark tone (for text readability)
- Overall feel: like a stone inscription tablet or temple wall panel

Front-facing flat UI element (not isometric). Warm stone color palette. Solid bright green (#00FF00) background for easy removal.

--ar 4:3 --sref [style-anchor-URL] --sw 100 --style raw --v 6.1 --no text, words, letters, watermark
```

---

### title-banner.png

```
[PASTE STYLE BLOCK]

A decorative horizontal banner header element for a game title. Inspired by Vijayanagara royal insignia and temple carvings. Features: ornate carved border, a Gandaberunda (two-headed eagle, the Vijayanagara royal emblem) as the central motif. Warm gold and stone colors.

Front-facing flat UI element (not isometric). Horizontal banner shape. Solid bright green (#00FF00) background for easy removal.

--ar 4:1 --sref [style-anchor-URL] --sw 100 --style raw --v 6.1 --no text, words, letters, watermark
```

---

## Selection Criteria

For atmosphere props:
1. Match the scene's isometric ~30 degree angle and upper-left golden hour lighting
2. Front face + right side visible (consistent with all other assets)
3. Add visual interest without competing with the 5 landmarks
4. Correct botanical species for Karnataka/Deccan region
5. Clean solid background for easy removal

For UI elements:
1. Feel authentically Vijayanagara — not generic "Indian" decoration
2. Readable — text areas must have sufficient contrast
3. Premium feel — this is the diorama's "frame"
4. Clean solid background for easy removal

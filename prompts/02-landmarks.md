# Stage 2: Landmark Buildings — The 5 Monuments of Hampi

**Pipeline position:** Stage 2 of 4 (after Background)
**Midjourney reference:** Use style anchor as `--sref`, attach background as image prompt for context
**Output:** `assets/landmarks/*.png` (generate on solid background → remove bg in post)
**Midjourney grid:** 4 variations per landmark → pick the best one each

---

## Base Prompt Template (All Landmarks)

```
[PASTE STYLE BLOCK]

Generate a single building for an isometric HD diorama game. This building will be composited ON TOP of a terrain background, so it must match:
- Isometric ~30 degree viewing angle, viewer looking from lower-left toward upper-right
- Front face and right side face visible (consistent facing for all buildings)
- Lighting from upper-left at ~45 degrees, golden hour, shadows falling lower-right
- Warm color palette: granite, golden sandstone, rich earth tones
- Painterly HD game art style, premium quality

IMPORTANT: Generate on a solid bright green (#00FF00) background for easy background removal in post-processing. The building should cast a subtle shadow on its base. Include a thin strip (~10-15px) of warm sandstone ground at the building's base for natural blending with the terrain.

SCALE REFERENCE: A tiny human figure at this scale would be about 15 pixels tall. The Virupaksha Temple gopuram is the tallest structure in the scene.

Building: [SPECIFIC DESCRIPTION BELOW]
```

## Relative Scale Between Landmarks

```
Virupaksha Temple — tallest (100% reference height, ~2x Lotus Mahal height)
Lotus Mahal — medium-tall (~50% of Virupaksha height)
Stone Chariot — medium (~40% of Virupaksha height, but very detailed)
Stepped Tank — medium, mostly horizontal (~35% of Virupaksha height, wider than tall)
Elephant Stables — widest building, medium height (~30% of Virupaksha height, ~2x its width)
```

---

## Landmark 1: Virupaksha Temple (Hero piece — largest)

**Position:** Back-center | **Aspect ratio:** ~7:8 (nearly square, slightly taller)
**Historical note:** Oldest functioning temple in India (7th century, expanded by Vijayanagara kings)

```
[BASE TEMPLATE]

Building: The Virupaksha Temple — a towering Dravidian temple complex. The tallest and most dominant structure in the entire diorama.

Main feature: A massive gopuram (pyramid-shaped gateway tower) rising 9 stories high, covered in intricate carved figures and decorative tiers. Each tier slightly smaller than the one below, creating a stepped pyramid silhouette. The gopuram is crowned with a barrel-vault roof with a kalasha finial on top.

Base: A walled compound with a pillared entrance hall (mandapa) visible through the gopuram gateway. Inner courtyard glimpsed within.

Materials: Grey granite base and walls. The gopuram has carved stone details with traces of original paint — faded ochre, deep red, and gold on the upper tiers. The stone is warm-toned from centuries of golden sunlight.

Isometric ~30 degree view — front face and right side face visible. The temple should feel MASSIVE — dwarfing everything else in the scene.

--ar 7:8 --sref [style-anchor-URL] --sw 100 --style raw --v 6.1 --no text, words, letters, watermark
```

---

## Landmark 2: Stone Chariot (Iconic centerpiece)

**Position:** Front-center | **Aspect ratio:** ~5:4
**Historical note:** Stone shrine shaped like a chariot at Vittala Temple. One of India's most photographed monuments.

```
[BASE TEMPLATE]

Building: The Stone Chariot of Hampi — the famous Garuda shrine at Vittala Temple. One of India's most photographed ancient monuments.

An ornate shrine carved entirely from granite to look like a temple chariot (ratha). About 40% the height of the Virupaksha gopuram but incredibly detailed.

Key details:
- Carved stone wheels (4 visible in isometric view) with intricate spoke patterns
- The chariot body has carved pillar details and a miniature gopuram-style roof
- An elephant or horse sculpture at the front (chariot being "pulled")
- Raised stone platform base
- The stone has a warm honey-gold patina

Materials: Light grey granite with golden-brown weathering. Fine carved details visible — geometric patterns, lotus motifs, mythological figures on the panels.

This should feel like a jewel-box of stone carving — smaller than the temples but incredibly intricate. Front face and right side face visible.

--ar 5:4 --sref [style-anchor-URL] --sw 100 --style raw --v 6.1 --no text, words, letters, watermark
```

---

## Landmark 3: Lotus Mahal

**Position:** Mid-right | **Aspect ratio:** ~1:1
**Historical note:** Elegant palace in the Zenana Enclosure. Unique Indo-Islamic fusion architecture — arched windows with lotus-bud domes.

```
[BASE TEMPLATE]

Building: The Lotus Mahal — an ornate two-story palace pavilion. About 50% the height of the Virupaksha gopuram. Graceful and elegant compared to the massive temples.

A symmetrical open pavilion with a distinctive multi-lobed roof shaped like a lotus flower opening. Indo-Islamic fusion architecture:
- Ground floor: pointed Islamic arches on all sides (open, pillared)
- Upper floor: smaller arched windows with ornamental screens (jali work)
- Roof: multiple pointed lotus-bud domes clustered together, central dome tallest, each with a finial on top
- Recessed balconies with decorative carved railings

Materials: Cream-colored lime plaster over brick and stone. Cleaner and lighter than the granite temples — this is a royal pleasure palace. Subtle pink-cream tones. Decorative stucco moldings around the arches.

The building should feel graceful and refined — like a precious ornament. Front face and right side face visible.

--ar 1:1 --sref [style-anchor-URL] --sw 100 --style raw --v 6.1 --no text, words, letters, watermark
```

---

## Landmark 4: Stepped Tank (Pushkarini)

**Position:** Mid-left | **Aspect ratio:** ~4:3
**Historical note:** Symmetrical stepped water tank used for ritual bathing. Stunning geometric architecture.

```
[BASE TEMPLATE]

Building: A royal stepped tank (pushkarini) — a symmetrical sunken water tank viewed from isometric above.

This structure sits within a visible stone-edged recess in the terrain. The top stone border is at ground level, with steps descending inward toward a central pool.

Key features:
- Perfect geometric symmetry — concentric rectangles of stone steps descending toward the center
- Each step level at a different depth, creating a mesmerizing stepped pattern when seen from above
- The central pool has still water reflecting the golden sky
- Stone pavilions or small mandapas at 2 corners of the top level
- Decorative carved pillars at the entrance steps
- The steps are made of dressed grey granite, very precise and regular
- A raised stone border/parapet around the outer edge at ground level, framing the entire tank

The visual effect should be almost hypnotic — the repetitive geometric steps creating a satisfying pattern. The water at the center catches golden hour light as a warm reflection. About 35% the height of the Virupaksha gopuram, wider than it is tall. Front face and right side face visible.

--ar 4:3 --sref [style-anchor-URL] --sw 100 --style raw --v 6.1 --no text, words, letters, watermark
```

---

## Landmark 5: Elephant Stables

**Position:** Front-right | **Aspect ratio:** ~16:9 (wide and horizontal)
**Historical note:** A long building with 11 domed chambers, each housing a royal war elephant. Indo-Islamic architecture.

```
[BASE TEMPLATE]

Building: The Elephant Stables — a long, impressive stable building. The widest structure in the diorama, about 30% the height of the Virupaksha gopuram but twice as wide as it is tall.

A long symmetrical building with a row of domed chambers. Each chamber has a tall arched entrance (big enough for an elephant to enter).

Key features:
- A row of connected chambers (show 5-7 visible in isometric view)
- Each chamber topped with a different dome style — some round, some fluted, some octagonal. This variety is the building's signature.
- Tall pointed arches as doorways (Indo-Islamic style)
- Crenellated parapet walls along the roofline
- A raised platform/walkway along the front

Materials: Dark grey-brown stone base with cream lime plaster on the upper walls and domes. The domes have subtle color variations — some slightly darker, some lighter, suggesting repairs over centuries.

The building should feel powerful and utilitarian but dignified — these housed the royal war elephants. Front face and right side face visible.

--ar 16:9 --sref [style-anchor-URL] --sw 100 --style raw --v 6.1 --no text, words, letters, watermark
```

---

## Selection Criteria (All Landmarks)

1. **Perspective matches** — isometric ~30 degree, front face + right side visible
2. **Lighting matches** — upper-left at ~45 degrees, consistent shadows lower-right
3. **Color temperature matches** — warm tones throughout, no cool/blue elements
4. **Architecturally recognizable** — someone who's visited Hampi should recognize each
5. **Solid green background** — clean #00FF00 for easy removal (or mostly uniform bg)
6. **Monumental scale feel** — grand structures, not toy models
7. **Relative scale is plausible** — Virupaksha is clearly the tallest, Stables clearly the widest
8. **Consistent style across all 5** — they should look like they belong in the same world
9. **Ground-contact strip** — thin base of sandstone ground for blending

---

## Post-Processing (Each Landmark)

1. Background removal — remove solid green bg, ensure clean alpha edges
2. Color-match to the background terrain (sample warm tones, compare)
3. Resize to target dimensions for the diorama layout
4. Test composite: place on background at target position, verify scale and angle
5. If one landmark looks "off" from the others, regenerate it with the accepted ones as `--sref`

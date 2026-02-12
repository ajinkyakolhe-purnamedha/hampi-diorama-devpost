# Style Block — Paste Into Every Prompt

Copy this block into every generation prompt after Stage 0 is accepted.
Use the accepted style anchor as `--sref` in every subsequent Midjourney prompt.
Update after each stage with learnings.

---

## Style Block (v1 — pre-generation)

```
Closely match the visual style, color palette, and perspective of the style reference image.

HD painterly digital illustration in isometric view for a premium strategy/diorama game.
Warm, rich color palette — vibrant but historically grounded, like a Civilization wonder screen or Octopath Traveler HD-2D background.

Color temperature: Warm golden hour — everything bathed in amber light.
- Granite surfaces: warm grey-brown with golden highlights
- Shadows: warm dark brown, never cool or blue
- Foliage: rich tropical green touched by golden light
- Water: warm teal reflections with gold shimmer
- Sky: amber-gold gradient, atmospheric haze

Lighting: Single source from upper-left at ~45 degrees. Consistent shadow direction falling lower-right. Long dramatic shadows. Warm bounce light in shadows.

Detail level: High detail on architectural elements — carved stone patterns, pillar fluting, dome ribbing should be suggested with confident brushwork (painterly, not photorealistic). Atmospheric perspective on distant elements (slightly hazier, lighter).

Perspective: Isometric ~30 degree viewing angle. Ground plane recedes upward. Buildings seen from above-and-to-the-side, with front face and right side visible. Viewer looks from lower-left toward upper-right. Consistent vanishing across all elements.

Style: Painterly HD game art with texture, depth, and atmosphere. Historically grounded and evocative. Rich saturated warm tones — this was a wealthy empire.
```

---

## Midjourney Parameters (append to every prompt)

```
--sref [style-anchor-URL] --sw 100 --style raw --v 6.1 --no text, words, letters, watermark
```

---

## Update Log

### After Stage 0
- Selected anchor: [filename / URL]
- Adjustments: [what to modify in style block based on actual output]
- Key colors sampled:
  - Boulder surface: #______
  - Temple stone: #______
  - Shadow tone: #______
  - Sky/atmosphere: #______
  - Foliage: #______

### After Stage 1 (Background)
- Lighting direction confirmed: [exact angle]
- Ground color: #______
- Atmosphere haze color: #______

### After Stage 2 (Landmarks)
- Consistent across all 5? [yes/no — which ones to redo]
- Scale relationships correct? [notes]
- Any style drift? [notes and corrections]

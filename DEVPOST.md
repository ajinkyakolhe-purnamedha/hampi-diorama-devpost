## Inspiration
Hampi's UNESCO World Heritage ruins — a city of 500,000 people that was the second-largest city in the world in 1500 CE, now mostly forgotten rubble and boulders. We wanted to bring it back to life as an interactive experience.

## What it does
An interactive isometric diorama of Hampi, capital of the Vijayanagara Empire. Pan across a living miniature world, click five historically accurate landmarks to explore their architecture and history, and watch the scene shift through golden hour to twilight with real-time lighting.

## How we built it
Phaser 3 game engine in a single HTML file — zero build system. AI-generated assets (Gemini) with Midjourney-structured prompts, all following a style anchor for visual consistency. Green chroma key backgrounds removed in real-time via pixel manipulation. Procedural fallbacks ensure the game runs even without image files.

## Challenges we ran into
Maintaining visual consistency across 13 independently generated AI assets. Getting the chroma key removal to handle edge blending without green fringing. Compositing 2D sprites onto an isometric background with convincing depth sorting.

## Accomplishments that we're proud of
Fully playable with zero dependencies beyond a CDN link. Every visual element has a procedural fallback — the entire game works without a single image file. The asset pipeline is documented and reproducible.

## What we learned
AI image generation needs strict style anchoring — without a shared reference image and consistent prompts (`--sref`), assets drift in style. Isometric games are deceptively hard: depth sorting, coordinate mapping, and camera math all compound.

## What's next for Indian Ancient City of Temples
Expanding to other lost Indian cities — Nalanda, Dholavira, Thanjavur. Adding ambient sound design, animated NPCs walking the paths, and a guided "tour mode" narrated with historical context. Potentially a VR walkthrough using the same asset pipeline.

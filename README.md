# Kanji Kami

A 3D kanji learning game where you restore a darkened Japanese mountain world by discovering kanji scrolls, studying them, painting each character, and conjuring what it means into the world.

You begin at night on a mountain summit, above a forest and a small town. Each scroll is a physical object in the world. Pick it up, read it, keep it in your bag, then paint the kanji to change the world around you.

## Play it

### Option 1: GitHub Pages (no install)

Once Pages is enabled for this repo (Settings → Pages → Deploy from a branch → `main` / root), the game runs at:

https://snehashishde.github.io/Kanji-Kami/

### Option 2: Run locally

```bash
git clone https://github.com/snehashishde/Kanji-Kami.git
cd Kanji-Kami
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

You can also just open `index.html` directly in a browser. The game is a single self-contained HTML file; it loads Three.js and fonts from CDNs, so an internet connection is needed.

## Controls

- Walk / fly around the world, follow the small light arrow and minimap dot to each scroll
- **E** (or click/tap the prompt) to pick up a scroll, inspect, and cast
- Paint each kanji stroke by stroke, starting on the red dot; **T** auto-paints a stroke for testing
- **Esc** skips a cinematic, **N** toggles night mode, **R** restarts the whole sequence
- Test buttons in the HUD jump straight to each spell

## Current playable sequence

- **日 (sun/day)** — paint the sun and bring daylight to the village
- **火 (fire)** — light the broken stone lantern, then watch the fire leak and spread fast through the forest, burning the trees black
- **山 (mountain)** — raise a circular mountain range that encompasses the fire so it cannot escape
- **雨 (rain)** — call the rain and finally put the fire out
- **木 (tree)** — slowly regrow one tree where a black tree stood
- **林 (woods)** — regrow one part of the woods
- **森 (forest)** — full-forest regrowth cinematic, green seeds rolling across the whole forest
- **門 (gate)** — conjure the great vermilion town gate at the village entrance, and watch its doors swing open

Restart resets the world, the scrolls, and your bag.

## Repository layout

- `index.html` — the whole game, one self-contained file
- `kanji/` — one folder per kanji chapter, with its original scroll and conjuring source files
- `world/` — original Three.js source scenes (Japanese trees, old houses, pond water, First Light prototype)
- `docs/ARCHITECTURE.md` — the per-kanji folder system design

## How learning works

Kanji Kami follows a visual mnemonic approach inspired by *Kanji Pict-O-Graphix*: each character is tied to a story and an image, basic elements come before compounds, and thematic chapters become places in the world. 木 (tree) becomes 林 (woods) becomes 森 (forest). The stories and artwork in the game are original.

The long-term research question behind the game is how embodied interaction, spatial storytelling, and context-aware AI assistance affect language learning, and when AI help supports a learner instead of replacing their effort.

## World

- Realistic 3D mountain, forest, pond, and old Japanese town
- Japanese tree species placed by region, with sakura at the summit gate
- Day and night, with a black cloud ring around the village that dissipates as the sun rises
- Built to stay lightweight and run cool: instancing, capped particles, adaptive quality

## Status

Actively in development by Snehashish De. More chapters are planned.

# Lumina Restore v2

Single-file photo editor prototype using Tailwind CSS, vanilla JavaScript, and HTML5 Canvas.

## Features
- Photo upload + built-in sample scene
- Undo history stack and master Reset
- Live Before / After comparison slider
- Tools:
  - **Erase:** Transparent brush + **AI Paint Mask** mode with prompt-driven **AI Smart Fill** (local diffusion/tint fallback + optional CORS-enabled external inpaint API endpoint)
  - **Restyle:** Color presets, film grain, and warmth
  - **Resize:** Custom width/height scaling
  - **Select:** Rectangular selection with crop or erase
- Background fill options & clean PNG export (excludes mask overlay)

## Run locally
```bash
python3 -m http.server 8000
```
Open `http://localhost:8000` in your browser.

# NAMMA RUSH — Chennai Chaos (நம்ம ரஷ் • சென்னை கலாட்டா)

A 3D Tamil Nadu political satire endless-runner game built with Three.js, procedural CanvasTextures, and Web Audio.

## Contents

- `namma-rush.zip` — Complete project archive (excluding `node_modules/`), containing:
  - `src/` — Full source code (`engine.js`, `models.js`, `characters.js`, `characterAssets.js`, `textures.js`, `audio.js`, `main.js`, `style.css`, `template.html`, `viewer.js`, `viewer.html`)
  - `dist/index.html` — Self-contained playable game bundle (no external CDN dependencies)
  - `dist/characters.html` — Interactive 3D Character Studio turntable & GLB exporter
  - `dist/manifest.json` — Android PWA fullscreen manifest
  - `build.mjs`, `package.json`, `package-lock.json`

## Quick Start

Unzip `namma-rush.zip` and open `namma-rush/dist/index.html` directly in a browser, or rebuild from source:

```bash
cd namma-rush
npm install
node build.mjs
```

# MK·78 — every key. every detail.

Custom 78-key keyboard landing — single-file dome & keycap study.

Referencia: `landing-pages/mk78-keyboard.html` (threeui)

Demo: Vercel (`vite`)

## Stack

- **Vite** (vanilla) → `dist/`
- **DOM + CSS** — keyboard component (roundedSlab, housing, caps, LEDs) 100% drawn in code, no images
- **Three.js 0.160** (importmap `unpkg`) — 9 floating keycaps real geometry (tile + cap + shadow + LED) + boot loader cap
- **GSAP 3.12 + ScrollTrigger** (jsDelivr CDN) — hero pin 4.2vh, craft zoom, lineage carousel, statement reveal, deck swipe, finish flip
- **Web Audio** — synthesised typing sound (no assets, per-key profile `normal/mod/wide/space`)
- **Tailwind CDN** — minimal utilities

## Efectos preservados (todos en 1 html)

- Loader con `bootmark` canvas 3D esc → torus + drop shadow
- Hero: caps CSS (`--s --r --d`) + `capsGL` WebGL layer `gl-on`, parallax `depth`, `bob -16px`, intro huddle → burst `INTRO_AT 1.5`
- Scroll exit `WMK78.exit.p` → `y 460 opacity 0 scale .55`, título out, `kb-scene` from `yPercent 155`, keys stagger random, MAGIC typing `charSpans` + press `y2 scale .97 --led #ff6a2b`
- Statement word split `*acc`
- Craft zoom 2.6 → `x -1330/-760/-240` pin 3vh
- Lineage `.lcol xPercent -33/-66` carousel 3 etapas
- Features `.fcol` reveal, Voices `tdeck` 5 cards `tSlots` deck swipe `x480 y-26 rot15`, Finish `shade/dark-layer` flip `went-dark`
- Playable boards — pointerdown / keydown lights `press` + LED orange + `Snd.press`/`release` + `showUserChar`
- Tailwind/GSAP CDN, Three importmap; 2428 líneas inline, 0 imágenes

## Estructura

```
index.html        ← mk78-keyboard.html byte-for-byte (2587 líneas)
vite.config.js
vercel.json       ← preset vite
package.json
```

## Desarrollo

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # dist/
npm run preview  # http://localhost:4173
```

## Deploy Vercel

- Framework: `Vite`
- Build: `npm run build`
- Output: `dist`
- Sin env vars. Todo es CDN + inline.

## Notas

- `mk78-keyboard.html` se mantiene byte-for-byte; Vite solo empaqueta como static (no transforma three/GSAP CDN).
- `mac-keyboard-preview.html` link queda 404 (demo externo no incluido) — no rompe layout.
- Respeta `prefers-reduced-motion`, `webglOK()` fallback a CSS caps, `no-gsap` fallback.

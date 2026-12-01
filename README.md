# Gesture Lab

A 3D form you sculpt with your hand, through the webcam. Personal project, presented at the school open house.

**Live demo:** https://shaiba-imane-gesture-lab.vercel.app

## Overview

- Real-time hand tracking with MediaPipe Hand Landmarker (21 landmarks per hand), running entirely in the browser: no image is sent or stored.
- A three.js scene with custom GLSL shaders: the form morphs between three shapes, with an iridescent palette and a glitch effect.
- Cursor smoothing with a One Euro filter, pinch detection with hysteresis to avoid flicker.
- Works on desktop and mobile (portrait and landscape), with a GPU → CPU fallback for hand detection.
- Fallback controls: mouse, touch and keyboard (arrow keys, Space / Enter). Respects `prefers-reduced-motion`.

## Gestures

| Gesture | Effect |
|---|---|
| Move | the form follows your hand |
| Pinch | grab and rotate |
| Quick pinch | switch shape |
| Open palm | make it breathe |

## Tech stack

HTML, CSS, vanilla JavaScript · three.js · GLSL · MediaPipe Tasks Vision

## Project structure

```
index.html            page, layout and UI
js/hand-control.js    reusable hand-tracking module (emits move / pinch / tap / palm events)
js/scene.js           three.js scene, shaders and gesture mapping
legal.html            legal notice, privacy and credits
```

## Run locally

No build step. Serve the folder with any static server, for example:

```bash
npx serve .
```

The camera requires `https://` or `localhost`.

## Deployment

Static site hosted on Vercel.

---

© 2026 Shaiba Imane. All rights reserved. Third-party libraries are credited in [legal.html](legal.html).

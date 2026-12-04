---
name: floating-smiley
description: Make a short three.js 3D animation of a cute character with a floating sphere head (smiley face) above a half-capsule body (rounded top, flat bottom). Use when the user asks for the floating smiley / head-and-body character animation, or a variation of it (new colors, moves, length, expression).
---

# Floating smiley animation

Start from `assets/template.html` (single HTML file, three.js r128 from cdnjs). Copy it, then change only what the user asks for.

## Character (keep unless asked)
- Head: sphere, radius `HR = 0.8`, yellow `0xffd34e`. Face features sit on the sphere surface via `onSurface(x, y)`: two eyes with glints, tube smile, pink cheeks.
- Body: `LatheGeometry` half capsule, radius `R = 0.7`, straight height `H = 1.0`, flat bottom, coral `0xff6f59`.
- Hands: two small floating yellow spheres (radius 0.17) beside the body, not attached; they bob, dip on the squash, rise on the jump, and the right hand waves at the end.
- Head and body are separate meshes; `GAP = 0.1` between them so the head floats. Head is in `headPivot`, body in `bodyPivot` (pivot at floor for squash).
- Shadow-only ground so the gap shows in the shadow.

## Animation
`DUR = 5` seconds, looping, driven by `pose(t)` with helpers `seg`, `bell`, `easeOutBack`, `easeInOut`:
1. 0–0.8s pop in
2. 0.9–2.0s look left/right, blink at 1.5s
3. 2.1–3.3s squash, jump, land — head lags behind
4. 3.4–4.4s full spin
5. 4.4–5.0s happy head tilt + wink + right-hand wave
Head floats with a constant gentle bob. Respect `prefers-reduced-motion`.

To change the length, change `DUR` and rescale the timing windows in `pose(t)`.

## UI
Replay button, progress bar, time readout at the bottom. Light/dark background via `light-dark()`.

## Deliver
Write the file to the working folder, then publish it as an artifact (publish_files, icon `animation`) and give the link. To verify locally, the CDN may be blocked: get three via `npm pack three@0.128.0`, point a copy of the page at the local `build/three.min.js`, and screenshot with Playwright (`--use-gl=swiftshader`).

---
title: Tech Stack
---

# Tech Stack

Tetre is a browser game.

| Layer | Choice |
|---|---|
| Engine | **Phaser 3** (3.90), WebGL |
| Language | **TypeScript** (strict) |
| Build | **Vite** |
| Unit tests | **Vitest** |
| Screenshots and end-to-end | **Playwright** (headless Chromium) |
| Art | Pixel art written as small scripts and rendered to PNG; placeholder art generated in code, swappable by texture key |
| Lighting | A custom 2D light pipeline: directional sun, normal maps, one post-processing pass |
| Interface | HTML and CSS layered over the canvas, with self-hosted fonts |
| Audio | Music and sound effects written as code and rendered to OGG |

## Why

- **Browser-native delivery** was a hard requirement.
- Phaser has mature tilemap, sprite and camera support.
- A command-line toolchain lets every contributor build, test and screenshot without an editor.
- Code-generated placeholder art means nothing blocks gameplay while real art is made.
- An HTML interface keeps text sharp at any window size without enlarging the pixel-art canvas, and sits outside the lighting and post-processing by construction.

## Look and feel constants

| Constant | Value |
|---|---|
| Internal resolution | 640 x 360 |
| Tile | 16 px |
| Character sprite | Traced from reference sheets (Silas: 26 x 40 px). Placeholders: 16 x 24 px |
| Movement | Grid-stepped, about 4 tiles/s walking, about 7 running |
| Audio | OGG, 44.1 kHz stereo; the M key mutes |

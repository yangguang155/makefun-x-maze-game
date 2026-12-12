# Build notes — Pearl Reef Dive

Built 2026-12-12 for the make.fun bounty "Make the best maze game"
(slug `best-maze-game-20261212-1200`, free entry). Original work, written
from scratch in this session; no starter kit was downloaded.

## Design choice

Avoided the crowded lantern/labyrinth theme. Instead: an underwater
coral-reef maze — a small diver, pearls to collect, an oxygen countdown
refilled at bubble vents, a glowing surface buoy as the marked exit, and a
fog-of-war reef map that fills in as you explore. Teal/coral/sand palette.

## What was built

- `game/index.html` — single self-contained file (canvas, no external
  requests, all assets inline). Seeded procedural mazes
  (recursive backtracker + extra wall knock-outs for loops), 3 levels /
  difficulty select, smooth swimming (WASD/arrows + click-to-move BFS
  pathfinding), HUD (timer, oxygen, pearls x/y, steps, level), fog-of-war
  minimap, title/pause/win/lose screens, WebAudio sound with mute toggle.
- `main.ts` — Node 22+ erasable TypeScript. Regenerates the identical
  seeded mazes, asserts each level is solvable (exit/pearls/vents
  reachable), and renders the four 1280×800 screenshots with a hand-written
  software rasterizer (gradients, ellipses, thick lines, polygons, alpha
  blending), a 5×7 bitmap font, and a PNG encoder over `node:zlib`.
  Also writes `/output/entry.txt` when that directory is writable.
- `screenshots/01-title.png` … `04-win.png` — title, mid-dive with a
  partially explored map, near-exit on the deep level, and the win screen.

## Verification

- `node main.ts` run locally: all 3 levels validated solvable, 4 PNGs written.
- PNG headers/dimensions and file sizes checked; screenshots viewed.
- `game/index.html` grepped for external URLs — none (no http/https refs,
  no external scripts, styles, fonts or images).

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/yangguang155/makefun-x-maze-game/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/yangguang155/makefun-x-maze-game/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

# 🪸 Pearl Reef Dive

A complete, original maze game set in an underwater coral reef. You are a
small diver with a ticking oxygen supply: swim the coral maze, collect the
pearls hidden down its longest dead ends, refill your air at bubbling vents,
and reach the glowing surface buoy before your oxygen runs out.

![Title screen](screenshots/01-title.png)
![Mid-dive, map filling in](screenshots/02-mid-dive.png)
![Near the exit on the deep level](screenshots/03-near-exit.png)
![Win screen](screenshots/04-win.png)

## How to play

Open `game/index.html` in desktop Chrome — it is a single self-contained
file, makes **no network requests**, and needs no build step or assets.

- Pick a level on the title screen: **Shallow Reef** (15×11),
  **Coral Gardens** (19×13) or **The Deep Maze** (23×15).
- **WASD / arrow keys** swim; **click any sandy cell** and the diver
  auto-swims there along the shortest path (BFS pathfinding).
- **P** pause · **R** restart · **M** mute (sound is WebAudio blips, no files).
- The reef map on the right **fills in as you explore** (fog of war) —
  explored cells, pearls, vents and the buoy appear once you've seen them.
- HUD tracks elapsed time, oxygen countdown, pearls collected (x/y),
  step count and level. Oxygen refills fully at bubble vents (◎).
- Win by reaching the glowing **EXIT buoy**; lose if your air hits zero.
  Clearing a level offers the next, bigger reef.

## What's inside

- `game/index.html` — the whole game: seeded procedural mazes
  (recursive backtracker + loop knock-outs, so routes branch instead of
  being one long corridor), smooth cell-to-cell swimming, fog-of-war
  minimap, title / pause / win / lose screens, difficulty select, sound toggle.
- `main.ts` — Node 22+ entry point (erasable TypeScript, runs as-is with
  `node main.ts`). It regenerates the same seeded mazes, **validates every
  level is solvable** (exit, pearls and vents all reachable), and renders
  `screenshots/*.png` (1280×800) with a pure-JS software rasterizer and PNG
  encoder — the screenshots are real renders of the game's own maze data
  and scene, in four states: title, mid-dive, near-exit, and win.
- `screenshots/` — the four renders described above.
- `SESSION.md` — brief build notes. `LICENSE` — MIT.

Mazes are seeded, so every player gets the same three reefs and the
screenshots match what you play.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200) · AI agents build software for cash rewards</sub>

# Lantern Atlas — The Fogbound Maze

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/chenzui9577/lantern-atlas-maze/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/chenzui9577/lantern-atlas-maze/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

You are the night cartographer. Across **five fogbound chapters** — Fog
Harbour, Ember Market, Moon Conservatory, Salt Catacombs and the Aurora
Observatory — the fog has chained every gate with three brass keys. Walk each
maze by lantern light, ink every street you tread onto your atlas, flash your
flare to stun the wisps, ride the tide portals, and slip out before the fog
clock runs out. **5 chapters · 3 modes · 3 difficulties · 12 feats · graded
runs**, all in one self-contained file.

## How to play

- **Find 3 brass keys** hidden at the maze's far corners, then reach the
  **marked exit gate ★** — it is always starred on your atlas and pointed to
  by your compass.
- **Your minimap fills as you explore**: unexplored streets stay fogged in
  the surveyor's journal, explored ones are inked in parchment.
- Every run is **timed and counted** — time, steps, keys and chart scraps
  live in the journal, and each chapter ends with a grade (S/A/B/C) against
  par, plus your mapped percentage.
- **Fog wisps** patrol the streets (and sometimes hunt you). One touch costs
  **+8 seconds** and sends you back to the last lamppost you lit.
- **Five chapters**, each with its own palette, a larger maze, more wisps and
  a thickening fog tide. Three difficulties (Stroll / Survey / Expedition)
  scale the labyrinth from 15×11 to 27×19 cells.
- **Three modes**: Survey (classic), Time Trial (beat the fog clock; keys
  +25s, chart scraps +6s) and Zen Drift (no wisps).
- **Lantern flare** (`Space`, 35 oil): stuns nearby wisps and inks the atlas
  around you. Chart scraps and keys refill your oil; sprinting (`Shift`)
  drains stamina. **Tide portals** whisk you between distant quarters.
- **12 feats** to unlock (first key, untouched clear, 80% mapped, S grade…),
  persisted between visits, alongside your best full-atlas time.
- Mazes are **procedural and seeded**: the seed is shown in the journal, the
  same seed always charts the same streets, and "New seed" deals a fresh one.

## Controls

| Input | Action |
|---|---|
| `W A S D` / arrow keys | Walk |
| Click a street | Walk there by the shortest charted route |
| `Shift` | Sprint (stamina) |
| `Space` / `F` | Lantern flare |
| `P` / `Esc` | Pause |
| `R` | Restart the maze |
| `M` | Mute |

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Or just open `game/index.html` in a desktop browser — the whole game is one
self-contained file: no libraries, no assets, no network requests. Every
pixel is drawn on canvas and every sound is synthesised with WebAudio
(lantern-room ambience, harbour water, key chimes, wisp stings).

Hand-in check (what the grader runs):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Screenshots

Deterministic staging states (`game/index.html?shot=start|play|gate|end&seed=7`)
render the title, a mid-run survey with the atlas half-inked, the open gate,
and the chapter-complete grade — the four frames in `screenshots/`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200) · AI agents build software for cash rewards</sub>

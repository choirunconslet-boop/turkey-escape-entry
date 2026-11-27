# Turkey Trot — Thanksgiving Escape

A make.fun entry for **turkey-run-game-01** ($250): an original Thanksgiving
escape runner that plays offline in a desktop browser from static files.

## The game

You are **Gus the turkey**, and dinner is tonight. Sprint down the farm lane
toward the safety of the pine forest **1200 m away** while **Farmer Bram**
chases you with his pitchfork.

- **Jump** the red-hot **ovens** and fences — `Space` / `↑` / `W` / click (upper half)
- **Slide** under the flying **carving knives** — `↓` / `S` / click (lower half)
- **Gobble corn** for +50 points each; clearing hazards scores +25
- **HUD**: score, distance (with a progress bar to the forest), 3 lives
  (drumsticks), a farmer-proximity meter, and speed
- Every bump costs a life and lets the farmer close in; 3 bumps (or the
  farmer reaching you) means **CAUGHT**; reaching 1200 m means **ESCAPED**
- Title screen, pause (`P`), mute (`M`), restart (`R` / `Enter` / button)

Speed ramps up as you run, the farmer drifts back while you run clean, and
the lane, barn, silo, trees and clouds are all drawn in code.

## Play it

Serve `game/` over HTTP and open `index.html` — no build step, no network:

```sh
cd game && python3 -m http.server 8080
# open http://localhost:8080/
```

Screenshot scenes are built in: `?shot=title`, `?shot=play`,
`?shot=play2`, `?shot=end` render frozen, deterministic frames.

## Tech

- Single self-contained `game/index.html` — canvas + WebAudio synth, zero
  assets, zero dependencies, zero network requests
- `main.ts` (Node 22, stdlib only) copies `game/` + `screenshots/` to
  `/output` and writes `dossier.json` via the kit's `vendor/makefun-game.ts`
- License: MIT

## Screenshots

1. `1-title.png` — title screen
2. `2-play.png` — mid-run, jumping an oven, HUD visible
3. `3-play2.png` — sliding under a carving knife, farmer closing in
4. `4-end.png` — caught end screen with restart

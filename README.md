# aurora-house-curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/hsk474117-art/aurora-house-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/hsk474117-art/aurora-house-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

Aurora House Curling — a complete offline top-down curling game: match vs AI, 2-player duels, the Aurora Cup tournament and trick-shot challenges, with hammer, curl, sweeping and takeouts under animated northern lights.

A complete, original curling game that plays offline in a desktop browser
from static files. You (teal) play a four-end match against the computer
(coral) on a top-down sheet: draw into the house, curl around guards,
knock out the shot stone, and sweep your stone home.

## Modes

- **Match vs AI** — four ends against Rookie, Club or Skip difficulty.
- **2 Players** — teal vs coral on the same mouse, full hammer rules,
  both sides can sweep their own stones.
- **Aurora Cup 🏆** — a three-round tournament: beat Rookie in the
  quarter-final, Club in the semi, and the Skip in the final.
- **Trick Shots 🎯** — five set-piece challenges (Button Draw, Double
  Takeout, Freeze, Around the Guard, Hammer Hero), scored out of 500.
- **Achievements** — unlock Button Hunter, Wrecking Crew, Avalanche and
  Aurora Champion as you play.

![Aiming at the house](screenshots/1-aiming.jpg)
![Sweeping a stone down the sheet](screenshots/2-sweeping.jpg)
![A crowded house in the final end](screenshots/3-house-battle.jpg)
![Scoring an end](screenshots/4-end-scoring.jpg)

## Play

Open `game/index.html` in a desktop browser. No server and no network
connection are needed; every file the game loads is under `game/`.

- **Mouse:** move to aim, drag on the ice to set power, release to throw.
  The mouse wheel fine-tunes power.
- **Keyboard:** `←`/`→` aim, `↑`/`↓` power, `Q`/`E` curl, `Space` throw.
- **Sweep:** hold the mouse button, `S`, `Shift`, or the Sweep button
  while your stone slides. Sweeping makes it travel farther and curl
  less; the brushed-ice trail shows where the brooms have been.
- `P` pause, `M` mute, `R` new match, `H` help.

## Rules in the game

- Six stones per team per end, four ends, extra end if tied.
- The team with the **hammer** throws last in the end; scoring gives the
  hammer to the other team, a blank end keeps it where it is.
- Only the team with the stone closest to the button scores — one point
  per stone closer than the opponent's best.
- A delivered stone that stops before the far hog line without touching
  another stone is removed. Stones leaving the sheet or crossing the
  back line are out.
- Stone physics include friction, curl from spin, elastic collisions,
  guards, draws, and takeouts. The computer chooses draws, guards, and
  takeouts at three difficulty levels (Rookie, Club, Skip).
- Sound is generated in the browser with WebAudio; there are no audio
  files and no external assets of any kind.

## Build / check

Requires Node.js 22.18 or later.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` into `out/` and writes
`out/dossier.json` with the vendored make.fun library. To play over a
local server instead of a file, run `node serve.ts` and open
http://localhost:8080.

## License

MIT — see `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=1vek447t&utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>

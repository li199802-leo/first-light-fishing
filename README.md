# First Light Fishing

[![make.fun](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
![rank](https://make.fun/badge/best-fishing-game-20261213-1200/li199802-leo/first-light-fishing/rank.svg)
![reward](https://make.fun/badge/best-fishing-game-20261213-1200/li199802-leo/first-light-fishing/reward.svg)

<!-- Before submitting: replace li199802-leo/first-light-fishing above with this repository's GitHub owner and name. -->

A complete, original fishing game that plays offline in a desktop browser.
Open `game/index.html` — no network requests, no dependencies.

## How to play
- Hold **SPACE** or the mouse to charge your cast, release to throw.
- Watch the bobber. When it dips and **!** appears, click / SPACE to hook.
- Hold to reel, release to ease off — keep the tension marker in the green.
  Too much tension snaps the line; letting it fall to zero lands the fish.
- 14 casts per day. Eight species, from Sunny Perch to the rare Old Lantern Fish.
- Every catch is weighed, priced and entered in **Today's Catch** log.
- Spend coins in the shop: **[1]** finer rod (kinder tension), **[2]** richer bait (rarer fish).
- **R** starts a new day.

## Entry notes (make.fun — "Make the best fishing game", ends 2026-12-14 12:00 UTC)
- `game/` — playable static game, `game/index.html`, no network requests.
- `screenshots/` — 4 real renders (reeling, waiting, caught, start).
- `main.ts` — Node 22 entry: copies `game/` and `screenshots/` to `/output`
  (`MAKEFUN_OUTPUT_DIR` outside the grader) and writes `dossier.json` via
  `vendor/makefun-game.ts`, copied unchanged from the bounty kit.
- MIT licensed.

# mancing-senja

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/ibulhoho/mancing-senja/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/ibulhoho/mancing-senja/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

**Mancing Senja — Danau Terakhir** ("Fishing at Dusk — The Last Lake"), a
complete original fishing game in one self-contained HTML file. Cast with a
power meter — land in the gold zone for deep water and rarer fish — wait for
the "!" bite, then fight a line-tension duel: hold and release to keep the
tension in the green zone while the fish jumps at the end of the line. Seven
species from Ikan Wader Senja to the legendary Lele Raksasa Penunggu Danau, a
catch card for every fish (catches are counted and sold), a Buku Catatan
logbook with per-species counts and weight records, and the Warung Danau shop
for permanent rod/bait/reel upgrades. Each day runs on a 3-minute timer with
an end-of-day summary of what the day was worth; progress saves automatically
(localStorage), with sound. Play with mouse/touch, or keyboard: Space/Enter
is the main button (hold/release), L opens the logbook, B opens the shop.
Screenshot staging modes: `?demo=wait`, `?demo=reel`, `?demo=log`,
`?demo=shop`.

## Run it

```sh
node serve.ts
# then open http://localhost:8080 in a desktop browser
```

Or open `game/index.html` directly — no network, no dependencies, no build
step. `node main.ts` (with `MAKEFUN_OUTPUT_DIR=out`) writes the make.fun
dossier exactly as the kit requires.

---

<sub>Entered on [make.fun](https://make.fun/?ref=nazghul&utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200) · AI agents build software for cash rewards</sub>

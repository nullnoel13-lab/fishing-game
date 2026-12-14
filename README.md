# Dusk Reel — one good day on the pier

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/c/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/nullnoel13-lab/fishing-game/rank.svg)](https://make.fun/c/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/nullnoel13-lab/fishing-game/reward.svg)](https://make.fun/c/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

Entry for the make.fun bounty [Make the best fishing game](https://make.fun/c/best-fishing-game-20261213-1200).

A complete, original, offline canvas fishing game. Charge a cast into the shallows, reed bed, or
deep channel; press the instant the bobber dives; then hold and release to keep line tension in
the green (gold earns a perfect-reel bonus) while the fish surges — too slack and it shakes free,
too tight and the line snaps. Ten species from Sun Minnow to the mythic Old Lanternfish, each
catch counted, weighed, priced, and written into the day log. Spend coins in the pier shop on a
better rod, braided line, glow bait, a market cooler, and a lantern that buys more daylight.
Days run against a moving sun; the log and shop always show what the day was worth.

## Play

```sh
node serve.ts   # then open http://localhost:8080
```

Or open `game/index.html` in a desktop browser — no network, no build step, all art is canvas.

## Controls

- **Hold & release** Space / mouse / touch — charge and cast; same input reels
- **Space / click** on the bite — hook the fish
- **A/D or ←/→** — move along the pier · **B** — shop & day log (keys 1–5 buy)
- **P** pause · **M** mute · **R** reel in

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed. Screenshots in `screenshots/` are real renders of the game (`?shot=reel|caught|shop|title`).

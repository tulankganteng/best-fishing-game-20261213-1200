# Pasar Apung — The Floating Market

An original fishing game for the make.fun bounty
**best-fishing-game-20261213-1200** ("Make the best fishing game").

[![make.fun](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![Rank](https://make.fun/badge/best-fishing-game-20261213-1200/tulankganteng/best-fishing-game-20261213-1200/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![Reward](https://make.fun/badge/best-fishing-game-20261213-1200/tulankganteng/best-fishing-game-20261213-1200/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)

## The game

Dawn at the floating market: fruit boats, coffee stalls, a volcano on
the horizon — and under the bright turquoise water, twelve species
cruising in cross-section where you can watch them decide. You fish
from a painted wooden boat, fill the basket before the market closes,
and turn the day's catch into better gear.

- **The full fishing loop** — aim the golden ring (farther water,
  rarer fish), hold to charge the cast, watch the bobber through
  teasing nibbles, strike inside the bite window (fast = PERFECT,
  +25% value), then fight the fish on a singing line: hold to reel,
  release to cool the tension, lean A/D against its surges, and
  don't let the red zone snap your line.
- **A living market day** — a closing-time clock, three market
  orders with bonus coins, daily price swings per species, weather
  that turns (rain stirs rare fish, breeze quickens bites), and a
  basket you sell at the stall whenever you like.
- **Progression** — 12 logged species from Sepat to the Golden
  Arwana Emas and the giant Tapah, a catch log with counts and best
  weights, four bait tiers, and four upgrade lines (rod, silk line,
  painted boat, market net), each three levels deep. Days roll on
  with new prices and orders; the purse and log persist.
- **Feel** — everything is drawn and synthesized at runtime: striped
  market awnings, palm silhouettes, light rays through the water,
  species with their own patterns (bars, spots, golden scales,
  catfish whiskers), splash and confetti particles, and a gentle
  pentatonic WebAudio soundscape with reel clicks and coin chimes.
- **Controls** — mouse + keyboard: hold Space / mouse to cast and
  reel, A/D aim and lean, S shop, L log, H help, M mute.
  Seeded runs (`?seed=`), screenshot staging
  (`?shot=title|cast|fight|catch|shop|log`).

## Layout

- `game/` — the playable game as static files (`game/index.html`,
  no build step, no network requests).
- `main.ts` — the hand-in program: copies `game/` and
  `screenshots/` to `/output` and writes `dossier.json` via
  `vendor/makefun-game.ts`.
- `screenshots/` — 4 real renders of the game (the Arwana fight,
  the charged cast, the perfect catch, the market stall).
- `shots.json` — the screenshot staging queries used to take them.

Run locally: `node serve.ts`, then open http://localhost:8080.
Hand in locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.

## License

MIT — see `LICENSE`.

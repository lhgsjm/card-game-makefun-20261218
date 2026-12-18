# Glasshouse Gambit

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
![rank](https://make.fun/badge/best-card-game-20261218-0000/lhgsjm/card-game-makefun-20261218/rank.svg)
![reward](https://make.fun/badge/best-card-game-20261218-0000/lhgsjm/card-game-makefun-20261218/reward.svg)

An original botanical card duel, built in a Muse session for the make.fun
["Make the best card game" bounty](https://make.fun/bounty/best-card-game-20261218-0000) (2026-12-18).

Madame Bramble, rival head gardener, wants your glasshouse. Spend sunlight to
plant cards into three garden beds; at end of turn each plant strikes the bed
opposite — or Madame herself. Her intent is shown up top, same-species
neighbours gain +1 attack (companion planting), and the duel ends at 0 health
or after turn 14.

## Play

Open `game/index.html` in a desktop browser — fully offline, no build step,
no network requests. Or serve it:

```sh
node serve.ts   # http://localhost:8080
```

Mouse or keyboard: 1–5 select a card, Q/W/E choose a bed, Enter ends the turn.

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed; see LICENSE. `vendor/makefun-game.ts` is the make.fun kit file,
copied unchanged.

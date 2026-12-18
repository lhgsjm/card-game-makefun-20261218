# Glasshouse Gambit

An original botanical card duel, built in a Muse session for the make.fun
"Make the best card game" bounty (2026-12-18).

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

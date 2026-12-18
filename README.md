# Ember Duel 🔥

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/nhoxsinno1/ember-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/nhoxsinno1/ember-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

A fast, fiery card battler against **Pyra, the Ember Witch**. One static
`game/index.html` — inline CSS/JS, hand-drawn SVG card art, zero network
requests, plays offline in any desktop browser.

## How to play

- Pick a difficulty (Easy / Normal / Hard) and start the duel. Both heroes
  start at 30 HP (Pyra gets more on Hard, less on Easy).
- Energy refills and grows by 1 every turn (up to 10). Draw a card each turn.
- **Click a card** (or press **1–5**) to play it: summon minions with
  attack/health, hurl damage spells, heal, raise shields, or surge your energy.
- Minions wake up next turn — **click a glowing minion** to attack. It clashes
  with Pyra's strongest minion, or strikes her directly if her board is empty.
- Chain **3+ cards in one turn** to build your combo: damage spells hit +2 harder.
- Press **Space** or the END TURN button; Pyra then plays her hand back at you
  with animated attacks. First hero to 0 HP loses.

18 distinct cards across four rarities (common, rare, epic, legendary) —
from the 1-cost Ember Imp to the 7-cost Ashen Dragon and the 11-damage Starfall.

## Run locally

```sh
node serve.ts          # then open http://localhost:8080
```

Demo staging for screenshots: `?scene=title|battle|victory|defeat&seed=7`.

## License

MIT © Long Ta

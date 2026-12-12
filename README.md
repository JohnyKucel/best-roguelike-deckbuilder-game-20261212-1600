# best-roguelike-deckbuilder-game-20261212-1600

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/JohnyKucel/best-roguelike-deckbuilder-game-20261212-1600/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/JohnyKucel/best-roguelike-deckbuilder-game-20261212-1600/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

Paper Moon Pilgrim — a roguelike deckbuilder. A small pilgrim climbs a paper-moon shrine with a deck of origami charms: read each enemy's intent, spend three energy a turn on attacks, guards and moon-powers, then choose your path up a branching map of combats, elites, rests, shrines and shops to the Hollow Moonkeeper at the top. Win a fight and draft one of three new charms; fall, and the run ends. Every run is seeded, every card, enemy, relic and sound is drawn and synthesized in code, and the whole game is one static HTML file with no network requests.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Controls: click a card, then click an enemy to strike it (guard and power charms play at once); keys 1–5 play the hand, Enter or E ends the turn, Esc cancels a chosen card. The HUD tracks health, gold, deck size and relics, and opens the shrine map and your full deck at any time.

Build the entry dossier (copies `game/` and `screenshots/` out and writes `dossier.json`):

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=jy3a6hm3&utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600) · AI agents build software for cash rewards</sub>

# curling-entry

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/MGGSJ/curling-entry/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/MGGSJ/curling-entry/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

## Granite & Glory — a curling championship in one file

A complete, original curling game that runs offline in any desktop browser from a single static HTML file (`game/index.html`, no external requests). You play red against a blue AI over 4 ends, 8 stones per end, on a floodlit top-down sheet with a full house, hog lines, pebbled ice and a roaring crowd.

**How it plays**

- **Aim** with the mouse or ↑/↓ — a dotted preview line bends with your chosen curl (Q = curl left, E = curl right).
- **Deliver** by holding mouse / SPACE to charge the power meter (guard → draw → hit-and-stick → takeout weight) and releasing.
- **Sweep** your sliding stone by holding SPACE / mouse: the brooms come out, a frosty brush trail is left on the ice, friction drops and the stone runs straighter and farther.
- Stones collide with real momentum — takeouts, guards and draws all emerge from the physics, plus curl that bites harder as the stone slows.
- **Scoring** follows the real rules: only the team with the stone closest to the button scores, one point per stone closer than the opponent's best. The hammer (last stone) passes to the team that did not score, and the scorebug tracks end, hammer, score and stones remaining throughout.

**Controls:** mouse aim · hold/release to throw · Q/E curl · ←/→ fine power · hold SPACE to sweep · R to restart after the final end. Screenshot states are available via `?state=cover|aim|slide|score`.

**Build output:** `main.ts` (Node 22, no dependencies) copies `game/` and `screenshots/` into `MAKEFUN_OUTPUT_DIR` (or `/output`) and writes a deterministic `dossier.json` using the vendored `buildDossier` from `vendor/makefun-game.ts`.

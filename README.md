![best-soccer-game-20261207-1600](https://make.fun/badge/best-soccer-game-20261207-1600.svg)
![rank](https://make.fun/badge/best-soccer-game-20261207-1600/r2184713087/best-soccer-game-20261207-1600/rank.svg)
![reward](https://make.fun/badge/best-soccer-game-20261207-1600/r2184713087/best-soccer-game-20261207-1600/reward.svg)

# Striker Cup — Pocket Soccer Showdown

A complete, original 5-a-side soccer game for the make.fun bounty
**[Make the best soccer game](https://make.fun/c/best-soccer-game-20261207-1600/)**.
It plays offline in a desktop browser from its own files — no network, no
build step, no assets: one self-contained `game/index.html`, canvas-drawn
pitch and players, synthesized WebAudio sounds.

## How to play

You are the **Azure Comets** (blue) against the AI **Crimson Foxes** (red).
A full match is 90 minutes on the clock, squeezed into 2 real minutes.

- **ARROWS / WASD** — move the player with the gold ring (auto-switches to the Azure player nearest the ball)
- **SPACE** — shoot at goal
- **X** — pass to the best-placed teammate
- **CLICK** — shoot toward the cursor
- **P** — pause, **R** — restart the match

Kick-off, dribbling, passing, shooting, tackling, diving goalkeepers,
goal celebrations, half-time, full-time result and instant rematch — a match
that can end, with a winner.

## Run it locally

```sh
node serve.ts            # serves game/ at http://localhost:8080
```

Open http://localhost:8080 in desktop Chrome and click (or press Enter) to
kick off. Screenshots are staged deterministically:
`?shot=start|play|goal|end` (with `&seed=1`).

## Files

- `game/index.html` — the whole game (original, written for this entry)
- `screenshots/` — 4 real renders of the game (title/rules, live play, goal, full time)
- `main.ts` — hands the game in: copies `game/` + `screenshots/` and writes `dossier.json` with the vendored make.fun library
- `vendor/makefun-game.ts` — the kit's dossier library, unchanged
- `serve.ts` — tiny local static server for play-testing
- `shots.json` — the four screenshot scenes

## License

MIT — see [LICENSE](LICENSE).

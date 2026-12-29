# Glacier House — Curling Duel

[![make.fun bounty](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/1656359380amini-crypto/glacier-house-curling1/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/1656359380amini-crypto/glacier-house-curling1/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

Entered in the make.fun bounty: https://make.fun/bounty/best-curling-game-20261228-2125

**One-liner:** A complete top-down curling match in one offline HTML file: aim, curl, charge, sweep, take out — four ends against an AI rival that draws and hits back.

## Play

Open `game/index.html` in a desktop browser. No build step, no network requests, no external assets — the whole game is one self-contained HTML file. Add `?demo=1` to see a frozen late-game hammer-shot scene (used for screenshots).

## How to play

- You (teal) vs an AI rival (coral): 4 ends, 4 stones per side per end, alternating throws, extra end on a tie.
- Aim with the mouse (dashed line shows the path), pick left curl / straight / right curl with `A` / `D` or the buttons.
- Hold Space (or press-and-hold on the ice) to charge power, release to throw. The teal band on the power meter is house weight.
- While your stone slides, hold `S` (or the Sweep button) to sweep: the stone runs farther and straighter, leaving a visible brush trail.
- Real curling rules, simplified: stones that don't cross the far hog line (without touching another stone) are removed, stones past the back line are removed, the side closest to the button scores one point per stone closer than the opponent's best, hammer passes to the team that didn't score and stays on a blank end.
- The AI reads the house each turn: it plays the takeout when you are sitting shot rock, otherwise draws in with human-like error.

## Build story

I built Glacier House as a single self-contained HTML file with zero external assets — every pixel of the sheet, house, stones and brush trail is drawn in canvas, and every sound is synthesized with WebAudio. The physics model covers friction, spin-driven curl that grows as the stone slows, elastic stone-on-stone collisions for takeouts, hog-line and back-line removals, and real end scoring with hammer rotation and an extra end on a tie. The AI rival reads the house each turn: it plays the takeout when you are sitting shot rock, otherwise draws in with human-like error. Sweeping is a real decision, not decoration — hold S and your stone runs farther and straighter, leaving a visible brush trail on the ice. A built-in demo scene (`?demo=1`) freezes a late-game hammer shot for screenshots. Scoring and collision logic are pure functions, unit-tested in Node; house weight is calibrated so the teal band on the power meter stops on the button.

## Repository layout

- `game/index.html` — the complete game (single file, offline)
- `screenshots/` — real rendered screenshots of the game
- `main.ts` — entry point: copies game/ and screenshots/ to /output and writes dossier.json
- `vendor/makefun-game.ts` — copied verbatim from the make.fun bounty kit

## License

MIT — see `LICENSE`.

# ChronoGuessr

Read the clues. Guess the year. Close guesses score best.

**[Play it here](https://jonathanlux360.github.io/ChronoGuessr/)**

ChronoGuessr is a single-player history game. Each round shows one clue about a mystery year, from anywhere between 3001 BCE and 2026. You guess the year, or pay points to reveal more clues first.

## How it works

- **Four clues per year:** Politics, Society, Technology, and Arts & Culture. One is free. Each extra clue costs more points.
- **Closer is better.** Scores fall on a log scale, so every year counts near the answer. An exact guess always scores full marks.
- **Fair across the ages.** Recent years are scored strictly and ancient years kindly.
- **Streaks.** Consecutive accurate rounds add up to a +30% bonus.
- **10 rounds per game.** Your results go to a personal leaderboard on your device.
- **Little rewards.** Exact and very close guesses get a gold border, and exact ones add a shine, confetti and (on Android) a buzz.

There are 220 years and over 1,100 hand-checked clues.

## Run it yourself

You need [Node.js](https://nodejs.org) 22 or later (the version the site is built with).

```powershell
npm install
npm run dev
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the game locally |
| `npm run build` | Checks the content, type-checks, and builds the site |
| `npm test` | Runs the unit tests |
| `npm run test:e2e` | Plays a full session in Chrome with Playwright |
| `npm run lint` | Lints the code |
| `npm run validate-content` | Checks every clue against the content rules |

## Built with

Vite, React and TypeScript (strict mode), with Zod for validating data and Vitest and Playwright for tests. There is no backend: the site is static and deployed to GitHub Pages.

## Project layout

- `src/game/` holds the game logic as pure TypeScript: scoring, streaks, session state and clue selection.
- `src/data/years.json` holds all the years and clues.
- `src/ui/` holds the screens and shared components.
- `src/config.ts` holds every tunable value.
- `scripts/` holds the content validator.
- `docs/` holds the content review checklists.

The full design is in the [specification](<ChronoGuessr — Game Specification v1.1.md>), and [CLAUDE.md](CLAUDE.md) sets out the working rules for the codebase.

## About the content

Every clue is one event that happened in its year, in 140 characters or fewer, with no digits in the text. A clue is shown only after a person has checked its date against a source. The validator fails the build if any clue breaks the rules.

## Privacy

The game uses [GoatCounter](https://www.goatcounter.com) for anonymous, cookieless analytics. It counts visits and a few events, such as starting a game or revealing a clue. It never records guesses, years or scores.

## Licence

Copyright (c) 2026 Jonathan Topaz. All rights reserved. See [LICENSE](LICENSE).

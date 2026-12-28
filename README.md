# ⛳ Golf Steroid

**Handicap, distance and green fees counted calmly.**

Built for golfers and club players: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Round log** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Golf Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Handicap differential: Score = 88, Course rating = 71.5, Slope = 128 → **14.57 index**
- Putts per hole: Total putts = 32, Holes = 18 → **1.78 putts**
- Fairways hit: Fairways hit = 8, Fairways possible = 14 → **57.14 %**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/golf-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Round log board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Handicap differential** (index)
- **Putts per hole** (putts)
- **Fairways hit** (%)
- **Greens in regulation** (%)
- **Driving distance gain** (m)
- **Club gap** (m)
- **Green fee per hole** (€)
- **Balls lost per round** (balls)
- **Round walking distance** (km)
- **Practice balls weekly** (balls)
- **Score vs par** (strokes)
- **Membership value** (€/round)

## Honest limits

- Planning estimates only: conditions, bodies and gear vary — check local rules, weather and safety guidance, and stop if anything hurts or feels unsafe.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.

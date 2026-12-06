# Container Blind-Box Auction — Game Design Notes

Design notes for a light, casual container blind-box auction mini-game.
Solo-developer scope: short sessions, touch-only controls, 2D, no real-time server.

> Status: design draft, in progress. Numbers in these notes are starting
> values for playtesting, not verified optima, unless a source is cited.
> No code, no art assets, no personal data in this repo.

## The game in one line

Bid for a sealed container, clean it up, open it, sell what is inside —
one loop, about 3 minutes, playable in fragments.

## Design goals

- Light and casual: one session is 2–3 minutes, one hand, tap and drag only.
- One clear loop: bid → clean → open → sell, then the next container.
- Skill, not only luck: timing, appraisal and selling all change the price.
- Solo-developer feasible: 2D, rule tables and preset content, no real-time
  multiplayer, no 3D, no live video.
- Honest economy: in-game currency only, probabilities disclosed,
  no real-money cash-out, no "guaranteed appreciation" claims.

## Contents

- [01 Concept](docs/01-concept.md) — what the game is and what it is not
- [02 Core loop](docs/02-core-loop.md) — the 3-minute loop and its economy
- [03 Timing bidding and game feel](docs/03-timing-bidding-handfeel.md) — the bidding mini-game and its tuning numbers
- [04 Appraisal](docs/04-appraisal.md) — the "diagnose the box" layer
- [05 Livestream selling](docs/05-livestream-selling.md) — the sell-side layer
- [06 Monetization and compliance](docs/06-monetization-compliance.md) — what is sold and what is never sold
- [07 Testing](docs/07-testing.md) — how the loop is tested

## References that shaped the design

- Sealed-bid container auction games (for example, BidKing on Steam,
  a multiplayer sealed-bid container blind-box game, launched 2026-04-16).
- Repair-and-resell games and cleaning games, where "make it visibly
  cleaner" is itself the reward.
- Appraisal-and-bargain games, where checking an item before buying
  is a skill.
- Livestream-simulation games, where audience heat changes the outcome.

## How the layers stack

The three optional layers were designed to stack on the same core loop,
in this order:

1. Appraisal — decide what the box is worth before bidding.
2. Timing bidding — land the bid in the green zone to pay less.
3. Livestream selling — sell the opened box to an audience for more.

Each layer can be built and tested on its own. None of them requires
the other two.

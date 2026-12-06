# 02 — Core Loop

One container, about 3 minutes, five stages.

## Stage 1 — Bid (about 30 seconds)

- Three containers are shown with a base price.
- The player places one blind bid on one container.
- A missed bid costs nothing and does not lock the session; the next
  round starts immediately.
- See [03 Timing bidding](03-timing-bidding-handfeel.md): the bid is
  placed by timing, not by typing a number. Landing in the green zone
  buys cheaper; landing near the centre buys cheapest.

## Stage 2 — Clean (about 30 seconds)

- The won container arrives dirty. The player drags to wipe / scrub it.
- Cleanliness runs 0→100% and is visible at all times: streaks disappear,
  the coating colour comes back.
- Cleanliness adds directly to the sale price: +1% per 10% cleaned,
  capped at +10%.
- Cleaning to 80% is enough to open the box. The last 20% is for
  players who want the full bonus, not a gate.

## Stage 3 — Open (about 30 seconds)

- Opening drops 5 item cards. Ordinary cards are workers or equipment;
  a rare card goes straight into the collection.
- Cards go into play immediately, not only into a bag: opened workers
  start working the stall at once.
- Opening probabilities are shown in the game, with a stated floor.
  The order of cards is not a fixed script.

## Stage 4 — Sell / defend the stall (about 90 seconds)

- Waves of customers arrive; workers serve them automatically and earn.
- Thieves and inspectors appear in the crowd; workers block them.
- The player's only action in this stage is to open supply packs that
  drop mid-wave — tearing one open immediately adds a temporary worker.
- No manual tower placement. Workers are automatic; the player only
  rescues with a torn-open pack.

## Stage 5 — Settle

```
sale price = contents value × cleaning bonus × stall performance
```

- Earnings unlock the next tier of container packs and new container zones.
- Beating a "big customer" unlocks a new zone.

## First playable version (one week of solo work)

- 1 scene (warehouse stall), 3 container types, 1 card pack
  (5-card pool, including 1 rare card), 1 customer wave + 1 thief wave,
  a cleaning bar and a settlement screen.
- Not in the first version: multiplayer, leaderboards, a second zone,
  any system beyond the collection catalogue.
- Acceptance test: a full loop runs in 3 minutes; within 5 seconds of
  opening, the player can see a worker earning; cleaning from 0 to 80%
  shows an obvious visual change.

## What is copied, what is not

- Copied: open-and-it-fights-at-once, tear a pack open mid-wave,
  visible-cleanliness bonus, rare-card chase, boss unlocks a new pack,
  cross-session growth.
- Not copied: a 7-hour campaign (this game is 3 minutes a loop plus
  cross-session growth); 6-player multiplayer and first-person 3D
  (replaced by 2D top-down dragging); repetitive late acts (only 3 zones,
  new stock rotates in weekly).

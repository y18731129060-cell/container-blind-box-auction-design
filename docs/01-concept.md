# 01 — Concept

## What it is

A casual mini-game about container blind-box auctions.

- The player bids on sealed containers without knowing exactly what is inside.
- The winning container is cleaned, opened, and its contents are sold.
- The profit funds the next bid. That is the whole game.

## What it is not

- Not a realistic auction simulator. Bidding is a 20–30 second timing
  game, not a long negotiation.
- Not a multiplayer game. Rival buyers are rule-based AI, resolved
  asynchronously. There is no real-time server and no live opponent.
- Not a collecting game first. Collection exists (rare items, a catalogue),
  but the core is the buy–clean–open–sell loop, not the catalogue.
- Not a gambling product. All bidding and opening use in-game currency
  only. Probabilities are disclosed, with a stated floor. There is no
  cash-out and no real-money resale.

## Target session

- One container: about 3 minutes.
- One sitting: 1–3 containers.
- Controls: tap and drag only. No keyboard, no precision aiming,
  no multi-finger gestures.

## Design constraints (deliberate)

- 2D only. One warehouse-stall scene, a container, a price bar, a grid.
- Content is tables: container pools, clue libraries, probability tables,
  audience-line libraries. New content is new rows, not new systems.
- Every mechanic must be explainable in one sentence to a new player
  in their first minute.

## Prototype reference

The starting prototype was a sealed-bid auction game: three containers
shown at once with a base price, one blind bid each, losing a bid costs
nothing and does not lock the session. That "losing costs nothing" rule
is kept on purpose — the game should feel like a market stall, not a
punishment loop.

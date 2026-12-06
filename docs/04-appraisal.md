# 04 — Appraisal ("Diagnose the Box")

## The idea

Every container is a "patient". Listen to the seller, look at the
outside, and the probabilities shift with each clue. The more accurate
the diagnosis, the cheaper the winning bid.

This layer adds reasoning to the bidding stage. It stacks with the
timing layer: diagnose first to set the price, then time the tap to
close the deal.

## One round (about 2 minutes per box)

1. Look: rust, water stains, seals, labels on the outside.
2. Ask the seller three questions — where it came from, how long it
   was stored, why it is being sold. Answers push the probabilities
   up or down.
3. Inspect, at a small cost each: peek through a small window, shake
   it and listen, weigh it.
4. Four possibilities, each with a probability bar, for example:
   brand-new electronics / water-damaged goods / empty box /
   prohibited goods. Each clue moves the bars.
5. Bet on the most likely one — place the bid.
6. Opening the box verifies the diagnosis. A fully correct diagnosis
   builds a "streak": the next box gets one free inspection. A wrong
   diagnosis (for example, paying a high price for water-damaged goods
   mistaken for new goods) loses money and resets the streak.

## Packing the winnings

Won goods come in different shapes (a large item takes 4 grid cells,
a small item 1 cell). Pack them by shape into the warehouse shelf /
container grid; a full grid gives a sale-price bonus. Space
utilisation is itself a profit lever.

## Why it fits a mini-game

- Controls are tap-to-choose only: read clues, ask, inspect, bid.
  Touch-first, nothing to teach.
- Very low performance cost: 2D lists, probability bars and a packing
  grid. No 3D, no real-time sync; bid resolution is local, settled
  asynchronously.
- Solo-developer feasible: probabilities are rule tables, seller
  answers are a preset phrase library, rival buyers bid by rules.
  No online versus, no image recognition. Content is a container pool,
  a clue library and a parameter table.
- Monetisation: ads first; purchases only for free-inspection counts,
  box skins and warehouse grid slots. Never for numbers.

## Biggest risks

- Too deep and it becomes hardcore; too shallow and it is pure random.
  The probability bars must be transparent — the player must be able
  to see "this clue moved water-damaged from 30% to 70%". Clue-to-outcome
  mapping must stay stable.
- Keep it about the goods only (water damage, damp, missing parts).
  Never use real disease names and never give real medical advice.
- The combination is the moat, not the single mechanic: appraisal alone
  already exists in other games. "Appraisal + bidding + packing" together
  is the part worth occupying first, because a light mechanic is easy
  to copy.

## Variant: scan instead of diagnose

A second implementation of the same layer: before bidding, spend one
limited scan to see a hidden base price or a hidden flaw directly.
Probability bars are the joy of reasoning; a scan is the joy of a
shortcut. Scan count is a natural purchase point and retention hook.

# 03 — Timing Bidding and Game Feel

## The idea

Bidding is a timing game, not a typing game. A pointer runs along a
countdown bar; the player taps when it is inside the green zone.
The closer to the centre, the cheaper the deal.

- Perfect zone (centre): cheapest price.
- Green zone (edges): a smaller discount.
- Too early: the deal closes at a high price.
- Too late: a rival AI buyer takes the container.

## The three numbers (starting values, not verified optima)

| Number | Starting value | Test grid (change one at a time) | Target (new players, first 10 rounds) |
|---|---|---|---|
| Pointer speed | one pass along the bar in about **1.8 s** | 1.4 / 1.8 / 2.2 s | Can follow it, never "it passed before I saw it" |
| Green-zone width | **20%** of the bar (centre 6% is the "perfect zone") | 16% / 20% / 26% | Land in the green zone 55–70%, in the perfect zone 15–25% |
| Judgement tolerance | green-zone edges extended by a small margin, so a tap just outside still counts as an edge price, not a miss | 0 / small / large | Fewer than 10% of players miss 3 times in a row; a miss is not frustrating |

- Combo rule: each consecutive hit widens the green zone by 1 percentage
  point, up to +5 points. A broken combo resets it.
- Discount curve (starting value): 50% off at the perfect centre,
  10% off at the green edge, linear in between.
- AUTO bidding is a safety net, not the better option: it always closes
  at the edge price and never gets the perfect discount.

## The six feel parameters

Game feel is tuned with six parameters, not by gut feeling. The same
six are reused in the cleaning stage, at the 80% cleaning milestone
only — not at every 10%, or the feedback gets tiring.

| Parameter | What it does in the bidding beat | Starting value |
|---|---|---|
| Hit-stop | A brief freeze when the tap lands, confirming "you hit it" | Perfect zone 70 ms, ordinary green zone 40 ms, miss 0 ms |
| Screen shake | A small shake, perfect zone only | Perfect zone: 3 px amplitude, 80 ms; ordinary green zone: none |
| Hit reaction | The hit box / price tag reacts | Price tag scales 1 → 1.12 → 1 in 120 ms; box sinks 2 px |
| Knock-back | The pointer bounces back a little where it landed; a rival buyer who is beaten steps back and greys out | Small bounce at the landing point |
| Effects | Green-zone flash in two tiers only, never full-screen | Perfect zone: gold particles + green edge glow; miss: grey afterimage only |
| Sound | Three sounds that must be tellable apart | Perfect zone: high "ding" rising in pitch; ordinary green zone: mid tone; miss: low dull thud; each combo step raises the pitch by a semitone |

The two easiest to overdo are screen shake and effects: start with the
perfect-zone tier only, leave ordinary green-zone feedback to sound
plus the hit reaction, and add more only after testing.

## How to test it (half a day)

1. Build an isolated prototype of this one bidding screen only. Do not
   wait for the full 3-minute loop.
2. Ten bids per setting, recording three numbers: green-zone rate,
   perfect-zone rate, consecutive misses. Run the three settings, pick
   one, then run 10 full rounds to check the beginner curve.
3. Pass line: at least 1 perfect zone in a beginner's first 10 rounds
   (there is a thrill), green zone more than half the time (not
   frustrating), AUTO rounds can still close a deal (the safety net works).

## What this layer is not

- Not a drawing mechanic. Drawing-based appraisal is a separate idea
  for a later version; timing plus drawing in the first version would
  fight each other for the player's attention.
- Not a change to the economy or compliance rules. In-game currency
  only, no pay-to-win numbers, a missed bid costs nothing — those rules
  are fixed across all layers.

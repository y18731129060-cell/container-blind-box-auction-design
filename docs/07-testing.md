# 07 — Testing

## The problem with mini-game end-to-end testing

A mini-game is drawn on one canvas. There are no DOM elements to click,
so the standard mini-program automation tools (which drive a simulator
by element selectors) do not apply. Plan the test hooks into the game
code from the start.

## Three routes, in order of solo-developer cost

1. **Inject input inside the engine (preferred).** Leave test hooks in
   the game code; a script sends synthetic touch events and reads the
   game's internal state to assert. Most stable and cheapest; a UI
   redesign does not break it.
2. **Image-recognition testing (backup).** Tools such as Airtest drive
   the game on a real device or simulator by looking at screenshots.
   Officially supports mini-games. Downside: a UI change means
   re-recording screenshots; good for smoke regression, not as the
   main route.
3. **Simulator main-flow pass + spot checks on 1–2 real devices.**
   A pass in the developer-tools simulator does not prove it passes on
   real devices. Keep real-device spot checks as the last ring.

## Test cases (by the merged loop: bid 30 s → clean 30 s → open 30 s → stall 90 s → settle)

### Main flow (must pass first)
1. One full round: enter → time the bid and close → clean to 80%+ →
   open 5 cards → defend the stall → settle, in 3 minutes, with
   currency and growth points changing per the settlement formula.

### Timing bidding (highest risk: pointer speed, green-zone width, judgement tolerance)
2. A tap at the green-zone centre is cheaper than at the edge; the
   discount falls off with distance from the centre.
3. Too early closes at a high price; too late and a rival AI buyer
   takes the container.
4. A missed bid costs nothing, does not lock the session, and the
   next round starts directly.
5. With AUTO bidding on, a deal still closes without any input.

### Cleaning
6. Cleaning 0→80% shows an obvious visual change; sale bonus +8%;
   at 100% the bonus caps at +10%, never above.
7. Cleaning below 80% still allows opening the box; the game never
   deadlocks there.

### Opening
8. Opening always yields 5 cards; a rare card enters the collection.
9. Disclosed probabilities and the stated floor match the numbers table.

### Stall defence
10. A supply pack dropped mid-wave can be torn open and the temporary
    worker joins immediately.
11. Thieves / inspectors are blocked by workers; when they are not
    blocked, the loss follows the rules — no more, no less.

### Settlement and robustness
12. Settlement formula: sale price = contents value × cleaning bonus
    × stall performance; growth points are issued correctly.
13. Killing the process mid-round / reconnecting after a disconnect:
    no currency lost, no reward issued twice, no stuck screen.
14. Every stage advances on timeout; the game never waits forever
    on one screen.

## What is not worth end-to-end testing

- Pure number functions (cleaning bonus, settlement formula): unit
  tests are faster and steadier. End-to-end only proves the chain
  runs through.
- Run 1 main-flow case + the 3 highest-risk cases (2, 4, 12) first,
  then add the rest.

## Open questions (to be decided before testing starts)

- Engine: the input-injection route depends on the engine. If it is
  Cocos Creator, synthetic touch events can reuse the tuning table in
  doc 03 directly for automated regression.
- Prototype sign-off: the merged-loop option must be chosen first;
  stage 1 test cases follow the final choice.

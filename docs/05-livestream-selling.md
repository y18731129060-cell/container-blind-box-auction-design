# 05 — Livestream Selling

## The idea

The won box is not opened — it goes straight to a livestream sale.
The hotter the chat, the higher the hammer price. One wrong line and
the viewers leave, or the lot fails to sell.

This layer completes the loop: appraisal prices the buy, timing closes
the bid, the livestream sells it. Buy, appraise and sell, in one chain.

## One round (2–3 minutes per box)

- The player is the auction streamer. The box sits on the livestream table.
- The audience is simulated chat plus asynchronous real bids. The last
  10 seconds before the hammer are a "rush countdown" and bids accelerate.
- A heat bar is the core resource: chat keeps throwing jokes, questions
  and doubts at the player. Answering a joke well adds heat, answering
  badly loses heat. Higher heat makes the audience bid more aggressively
  (a bid multiplier rises). Zero heat and the audience leaves; the box
  does not sell.
- The selling-point tag is invented by the player: the box shows only
  one tag (for example, "said to have held a game console" or "previous
  owner was a collector"). The wilder the tag, the hotter the chat —
  but if the opened goods do not match the tag, reputation drops.
  Low reputation means the next audience arrives already suspicious.
- Fan progression: fan count unlocks livestream-room decorations and
  streamer levels; 10,000 fans unlock a "special auction" (a whole
  cabinet at once). Streamer personas (honest vs. boastful) change the
  audience mix: honest sells steadily at a lower price; boastful sells
  higher but risks a reputation crash.

## Why it fits a mini-game

- Controls are tap chat replies and tap the hammer. Touch-first,
  nothing to teach. One box per 2–3 minute round fits fragmented time.
- Very low performance cost: a 2D livestream room plus a chat list.
  No real livestream, no real-time audio or video. The audience is
  simulated chat plus asynchronous bids — no real-time server.
- Solo-developer feasible: a chat-line library, a heat rule table and
  a bid rule table. No AI generation, no real person streaming.
  Content is a container pool and a chat-line library, added row by row.
- Monetisation: ads first; purchases only for room decorations,
  streamer skins and special-auction unlocks. Never for numbers.

## Biggest risks

- Compliance red line: a simulated livestream is fine; a real
  livestream and real tipping are not. Chat content must be moderated,
  and player-typed chat (user-generated content) is expensive to
  moderate — start with simulated chat only, where the player selects
  replies instead of typing.
- Heat must be forgiving: one wrong answer should not sink a whole
  show. Give beginners an "honest persona" safety net (steady sales
  at a lower price, no failed lots), the same lesson as the AUTO
  bidding safety net in the timing layer.
- The shell is already used by other games; the difference is what is
  sold (blind-box containers, not DIY toys) and the mechanism
  (chat bids plus heat-based pricing), not the words "livestream sale".
- In-game exaggeration must stay a game mechanic (a buyer who opens
  the box may leave a bad review and cost reputation). Marketing copy
  must never touch "guaranteed appreciation" or "cash-out resale".
- A light mechanic is easy to clone. Ship fast and occupy the
  "livestream auction" slot first.

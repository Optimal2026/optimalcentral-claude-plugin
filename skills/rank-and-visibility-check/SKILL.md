---
name: rank-and-visibility-check
description: Check organic keyword rank and search visibility for the seller's Amazon products in OptimalCentral. Use when the seller asks where a product ranks, whether rank moved, which keywords dropped off page one, which competitors show up above them, or whether AI shopping assistants recommend the product.
---

# Rank and visibility check

Tell the seller which keywords moved, which fell off page one, and who shows up instead.

## Pull the data

1. `list_rank_keywords`. Read-only.
2. For each keyword whose position changed between the two latest scans, call `get_rank_history` with its `keyword_id`. Cap this at 5 keywords.
3. `list_visibility_trackers`. Read-only.
4. For each tracker, call `get_visibility` with its `tracker_id`. Cap this at 3 trackers.

If the seller has no tracked keywords and asks to track one, `add_rank_keyword` uses one tracked-keyword slot. Ask first: "Track 'insulated water bottle' for B0XXXXXXXX? It uses one keyword slot." Only call it after the seller says yes, and pass on the quota numbers from the result.

## Write the answer

**Moved this week.** Each keyword that changed: keyword, ASIN, old position, new position.

**Off page one.** Keywords where the latest position is null with status "ok".

**Scan didn't land.** Keywords with any other status. Rank is unknown for these.

**Top 10 visibility.** Per tracked ASIN: on how many of its search terms it appeared in the organic top 10.

**Who shows up instead.** The competitors from the organic results, per term.

**AI shopping assistants.** Report only if `source` is "measured". If `source` is "simulated", say "this is a simulation, not an answer Amazon gave". Skip it when it is "no_data" or null.

## Rules

- A null position with status "ok" means not on page one. A null position with any other status means unknown. Never mix the two.
- A visibility check with `appeared: null` is unknown, not absent.
- Never describe a simulated assistant answer as what Alexa for Shopping said.

End with: "Track more keywords at optimalcentral.com/rank-tracker."

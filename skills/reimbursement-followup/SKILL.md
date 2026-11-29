---
name: reimbursement-followup
description: Show how much money Amazon owes the seller for lost, damaged or unreturned FBA units, from OptimalCentral. Use when the seller asks about FBA reimbursements, lost or damaged inventory, refunds that never came back, claim deadlines, or fee overcharges.
---

# Reimbursement follow-up

Tell the seller how much Amazon owes them, and which claim to file before its deadline passes.

## Pull the data

Call `get_reimbursement_summary` with `days: 90`. It is read-only, so call it without asking. If the seller asks about a longer period, use up to `days: 365`.

If the result is empty, the seller has not connected Amazon Seller Central on optimalcentral.com yet. Say so in one line.

## Write the answer

**Open now.** Detected value not yet filed, in dollars. Add "plus N claims with no value yet" when `unvalued_count` is above 0.

**File first.** The open claim with the nearest filing deadline: type, value, deadline date.

**Biggest open claims.** Up to 5, highest value first: type, value, deadline.

**Already recovered.** Filed and recovered totals for the window.

**Fee overcharges.** Report `fee_refund_estimates` on its own line, as "about $N, paid only if Amazon re-measures the item".

## Rules for the numbers

- An unvalued claim is unknown, not zero. A lost, inbound or removal claim has no value until the seller enters a unit cost. A return claim has none until a refund amount exists.
- Never add fee-refund estimates to the loss-claim totals.
- Money is in cents in the tool result. Convert to dollars.

End with: "File claims at optimalcentral.com/reimbursements."

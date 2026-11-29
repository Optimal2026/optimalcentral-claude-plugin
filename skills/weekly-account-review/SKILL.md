---
name: weekly-account-review
description: Weekly review of an Amazon seller's account in OptimalCentral. Use when the seller asks how the business did this week, wants a Monday briefing, a weekly summary, "what needs my attention", or a status check across sales, ads, inventory and reimbursements.
---

# Weekly account review

Give the seller one page: what changed this week, what it cost or earned, and the three things to do first.

## Pull the data

Call these OptimalCentral tools. They are all read-only, so call them without asking.

1. `get_sales_summary` with `days: 7`, then again with `days: 30` for the baseline.
2. `get_action_queue` with `limit: 10`.
3. `list_ads_alerts` with `days: 7`.
4. `get_agent_activity` with `days: 7`.
5. `get_inventory_status`.
6. `get_reimbursement_summary` with `days: 90`.

If a tool returns an empty result or a `note`, say what is missing in one line and move on. Do not stop the review.

## Write the review

Use this order. Lead each line with the number.

**Sales.** 7-day ordered sales and units. Compare the 7-day daily average with the 30-day daily average. Name the change in percent. If `days_missing` is above 0 for a figure, say how many days are missing.

**Do these first.** The top 3 items from the action queue. For each: the figure, what to do, and the optimalcentral.com page where the seller acts on it.

**Ads.** Each alert from the last 7 days in one line: campaign, what happened, the number.

**What Ossy did.** Group by verb: found, prepared, applied, reverted. For an applied row, say whether it ran under the seller's standing authorization or the seller approved it. List `prepared` rows as "waiting for your approval".

**Inventory.** Count of reorder-now SKUs, with the lowest days of cover. Count of stranded SKUs.

**Money Amazon owes you.** Open claims value and the claim with the nearest filing deadline.

## Rules for the numbers

- Never add up action-queue items. The same wasted spend can appear in more than one item. Show each item's own figure.
- `estimate_cents` is an estimate. Write "about" before it and do not call it money in hand.
- An unvalued reimbursement claim is unknown, not zero. Report `unvalued_count` beside the total.
- Ad figures for the last 3 days can still change. Say so if you quote them.
- Sales windows are rolling days, not a calendar month. Do not call a 30-day total "this month".
- Never describe an approved change as automatic.
- Money is in cents in the tool results. Convert to dollars with the reported currency.

End with one line: "Act on any of these at optimalcentral.com."

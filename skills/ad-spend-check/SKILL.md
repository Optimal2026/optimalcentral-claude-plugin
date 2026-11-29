---
name: ad-spend-check
description: Find wasted Amazon ad spend with OptimalCentral. Use when the seller asks about ACOS, campaigns spending without sales, wasted ad spend, spend spikes, PPC problems, or what Ossy changed in their ads.
---

# Ad spend check

Show the seller where ad money went without orders, and what Ossy already did about it.

## Pull the data

1. `list_ads_alerts` with `days: 14`.
2. `get_agent_activity` with `days: 14`.
3. `get_action_queue` with `limit: 20`. Keep only the ad items.

All three are read-only. Call them without asking.

If there are no alerts and no ad activity, check whether the seller has connected an Amazon Ads account on optimalcentral.com. Say so in one line.

## Write the answer

**Spend with no orders.** Each alert for high spend with no orders, or clicks with 0 orders: campaign, spend, days.

**ACOS up.** Each ACOS alert: campaign, ACOS before and after.

**Spikes.** Each spend spike: campaign, the jump.

**What Ossy did.** Ad rows from the activity log. Say which ran under the seller's standing authorization (for example, negative keywords added or ads paused for out-of-stock products) and which the seller approved. List prepared changes as "waiting for your approval at optimalcentral.com/activity".

**Worth the most.** The ad items from the action queue, each with its own figure.

## Rules for the numbers

- Amazon validates ad traffic for up to 3 days and restates conversions 1, 7 and 28 days after a click. Say that the last 3 days can still change.
- Never add up action-queue items. They can price the same wasted spend twice.
- Never describe an approved change as automatic.
- This plugin never changes a bid, budget or campaign. Bid and budget changes are approved one by one on optimalcentral.com.

End with: "Review and approve changes at optimalcentral.com/activity."

---
name: reorder-check
description: Check which Amazon FBA SKUs need reordering, using OptimalCentral inventory data. Use when the seller asks what to reorder, which products will stock out, how many days of stock are left, about stranded inventory, overstock, or inbound shipments that are late or short.
---

# Reorder check

Tell the seller which SKUs to reorder today, which can wait, and which have a problem Amazon has to fix.

## Pull the data

1. `get_inventory_status`. This is the latest nightly FBA snapshot.
2. `get_sales_summary` with `days: 30`, for context on overall sell-through.

Both are read-only. Call them without asking.

If `get_inventory_status` is empty, no snapshot has synced yet. Tell the seller to connect their Amazon Seller Central account on optimalcentral.com, and stop. An empty result does not mean inventory is healthy.

## Write the answer

**Reorder now.** Each reorder-now SKU, sorted by days of cover, lowest first. One line each: SKU, days of cover left.

**Reorder soon.** The count, and the SKU with the least cover.

**Already on the way.** Counts of SKUs ordered, in transit, order overdue, and still short after shipment. Call out "order overdue" and "still short" by name. Those need a follow-up with the supplier or Amazon.

**Stranded.** Each stranded SKU. Stranded units cannot sell until the listing is fixed.

**Overstock.** The count. Overstock ties up cash and can add storage fees.

## Rules for the numbers

- `days_of_cover` is Amazon's Total Days of Supply from the FBA inventory report. Say "Amazon reports N days of supply".
- The open-order counts overlap the state counts. The same SKU appears in both. Never add an open-order count to a state count or to a total.
- "Unknown" means Amazon left a number blank, so no state could be worked out. It is not the same as "no sales".
- SKUs already ordered or in transit are left out of the reorder-now list on purpose. Do not tell the seller to reorder them again.

End with: "See every SKU at optimalcentral.com/inventory-planner."

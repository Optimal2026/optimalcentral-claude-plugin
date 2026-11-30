---
name: listing-fix-priority
description: Rank which Amazon listing fixes to make first, from OptimalCentral listing audits. Use when the seller asks what is wrong with a listing or which listing to fix first.
---

# Listing fix priority

Tell the seller which listing to fix first, and the three fixes on it that matter most.

## Pull the data

1. `list_audits` with `limit: 20`. Read-only, call it without asking.
2. Pick the listings with the lowest overall score. Call `get_audit` on up to 3 of them.

If the seller names an ASIN that has no audit, say so and point them to optimalcentral.com/ai-audit to run one. This connector only reads; it cannot start an audit.

## Write the answer

**Fix first.** The listing with the lowest score: ASIN, product name, score.

**The 3 fixes that matter most on it.** Take the highest-priority findings. For each: what is wrong, the fix in one sentence, and the rule it breaks if the checklist names one.

**Next in line.** The other audited listings, lowest score first. One line each: ASIN, score, the single biggest issue.

## Rules

- Quote findings as the audit states them. Do not invent new checks.
- The listing-standards checklist is a fixed rule check. Present its failures as rule breaks, and the audit's other findings as recommendations.
- Listing changes are made in Seller Central or on optimalcentral.com. This plugin never edits a listing.

End with: "Open the full audit at optimalcentral.com/dashboard."

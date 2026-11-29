# OptimalCentral for Claude

OptimalCentral is the operating system for your Amazon business. This plugin brings it into Claude. Ask a question, and Claude answers from your own OptimalCentral data: sales, ads, inventory, listing audits, keyword ranks and reimbursement claims.

## What you can ask

| Skill | Ask Claude |
|---|---|
| Weekly account review | "How did my Amazon business do this week?" |
| Reorder check | "Which SKUs do I need to reorder now?" |
| Listing fix priority | "Which listing should I fix first?" |
| Ad spend check | "Which campaigns spent money with no orders?" |
| Reimbursement follow-up | "How much does Amazon owe me for lost or damaged units?" |
| Rank and visibility check | "Did my keyword ranks move this week?" |

Each skill tells Claude which OptimalCentral data to pull, in what order, and how to report it. For example: never add up items that can overlap, and say "unknown" when Amazon left a number blank instead of writing 0.

Ossy, your AI employee, works on your connected account. Ask Claude what Ossy did this week and it lists each change, and whether it ran under your standing authorization or you approved it.

## What you need

- An OptimalCentral account on the Brand or Enterprise plan, or in the 14-day free trial (read-only during the trial). The Pro plan does not include this connection.
- Listing audits, keyword ranks and visibility work without connecting Amazon.
- Sales, inventory and reimbursements need your Amazon Seller Central account connected on optimalcentral.com. Ad alerts need your Amazon Ads account connected.

Start a free trial at [optimalcentral.com](https://www.optimalcentral.com).

## What this plugin connects to

This plugin connects to one server: the OptimalCentral connector at `https://www.optimalcentral.com/mcp`. You sign in with your OptimalCentral account the first time Claude uses it.

- The plugin contains instructions only. It runs no scripts, hooks or local programs.
- It sends no data anywhere except the OptimalCentral connector.
- 13 of the connector's tools only read data. 2 tools start new work inside OptimalCentral: a new listing audit (uses one ASIN from your plan) and a new tracked keyword (uses one keyword slot). Claude asks you before it calls either one.
- Nothing in this plugin changes your Amazon account. Bids, budgets, listing edits and approvals stay on optimalcentral.com.

OptimalCentral answers to you alone. It never pools your data across accounts. Privacy policy: [optimalcentral.com/privacy.html](https://www.optimalcentral.com/privacy.html).

## Help

- Setup guide: [optimalcentral.com/help/mcp](https://www.optimalcentral.com/help/mcp)
- Email: support@optimalcentral.com

## License

MIT. See [LICENSE](LICENSE).

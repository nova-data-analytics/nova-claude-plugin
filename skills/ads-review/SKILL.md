---
name: ads-review
description: Audit Amazon Sponsored Products and prepare bid, budget and negative keyword changes. Use when the user asks about PPC, ACoS, TACoS, wasted ad spend, search terms, bids, budgets or negative keywords.
---

# Amazon ads review

1. Call `query_metrics` with `cogs` for the last 30 days. If its answer carries `cogsNotice`, say it first: without the cost of goods, the break-even ACoS and the profit after ads below are overstated, and a campaign shown as profitable can lose money. Offer to fill the costs (`get_setup` domain cogs, then `import_cogs`).
2. Call `query_advertising` for the same period by campaign with `spend`, `sales`, `acos`, `breakEvenAcos` and `profitAfterAds`, so the user sees which campaigns lose money, not only which have a high ACoS.
3. Call `query_search_terms` for the same period, grouped by `searchTerm`. Flag search terms with spend and no orders, and terms that convert in automatic campaigns but are not yet targeted as exact keywords.
4. Before proposing a negative, find where the term spent: `query_search_terms` with `searchTerms` set to the term, grouped by `adGroup`. Then call `list_negative_targets` with `q` set to the term. A negative blocks only the ad group or campaign it sits in: if it exists elsewhere but not where the term spent, propose it where the term spent.
5. Present the findings as a short list: what to cut, what to add, what to raise, each with its spend and result.
6. If the user wants to apply changes, read the current values with `get_ads_settings`, then call `update_ads_settings` with the rows. It never writes: it returns a link where the user checks each line and confirms on Nova. Tell the user the changes affect what they spend. Afterwards, `get_ads_change_status` shows whether Amazon applied them.

Sponsored Products changes are available on Seller Central accounts only.

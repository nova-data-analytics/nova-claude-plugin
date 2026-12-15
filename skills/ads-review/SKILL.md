---
name: ads-review
description: Audit Amazon Sponsored Products and prepare bid, budget and negative keyword changes. Use when the user asks about PPC, ACoS, TACoS, wasted ad spend, search terms, bids, budgets or negative keywords.
---

# Amazon ads review

1. Call `query_advertising` for the last 30 days by campaign: spend, sales, ACoS, and compare with the product margin from `query_metrics` so the user sees which campaigns lose money, not only which have a high ACoS.
2. Call `query_search_terms` for the same period. Flag search terms with spend and no orders, and terms that convert in automatic campaigns but are not yet targeted as exact keywords.
3. Call `list_negative_targets` before proposing a negative, so you do not propose one that exists.
4. Present the findings as a short list: what to cut, what to add, what to raise, each with its spend and result.
5. If the user wants to apply changes, read the current values with `get_ads_settings`, then call `update_ads_settings` with the rows. It never writes: it returns a link where the user checks each line and confirms on Nova. Tell the user the changes affect what they spend. Afterwards, `get_ads_change_status` shows whether Amazon applied them.

Sponsored Products changes are available on Seller Central accounts only.

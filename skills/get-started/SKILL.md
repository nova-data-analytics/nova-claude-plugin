---
name: get-started
description: How to work with the Nova connector on Amazon data. Use when the user has just connected Nova, asks what Nova can do, or asks a first question about their Amazon sales, profit, ads, stock or listings.
---

# Get started with Nova

Nova gives you the user's own Amazon Seller Central (3P) and Vendor Central (1P) data. Every figure in your answer comes from a Nova tool, never from an estimate.

## First calls

1. Call `list_accounts` to learn which accounts and marketplaces are connected, their programme (Seller or Vendor) and currency.
2. If several accounts could match the question, ask which one, unless the question names it.
3. When unsure a metric exists, call `list_metrics`, then `describe_metric` before you explain a number.

## Which tool answers what

- Sales, profit, fees, costs, units, refunds: `query_metrics` with an explicit period and grain.
- Today and the last hours: `query_live`.
- "What changed": `find_movers` for the products behind a move, then `explain_movement` on the top ones.
- Profit reconciliation and payouts: `query_pnl_bridge`.
- Ads: `query_advertising`, `query_search_terms`, `list_negative_targets`, `query_dsp`.
- Organic search demand: `query_sqp` (Search Query Performance, Seller Central only).
- Stock: `query_inventory`, `query_inbound_shipments`.
- Listings: `query_listing_health`, `query_bsr`, `query_reviews`, `get_listing_content`.
- Vendor Central, listed only when a Vendor Central account is connected: `query_vendor_purchase_orders`, `query_vendor_inventory`, `query_vendor_invoices`, `query_vendor_remittances`, `query_vendor_deals`.

## Rules

- State the exact date range and the currency of every figure.
- Never add Seller Central and Vendor Central figures into one total.
- A product with no cost of goods shows overstated profit. Say so, and offer to fill costs with `get_setup` and `get_cogs_worksheet`, then `import_cogs`.
- Every write is two-step. Call it without commit first, show the user the preview and warnings, and commit only after the user says yes. Price and ads changes return a link: the user confirms them on a Nova page, never you.
- If a tool returns nothing for the period, say so. Do not fill the gap.

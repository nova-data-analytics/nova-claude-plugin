---
name: repricing
description: Reprice Amazon listings with the seller's own rules and floors built on real profit, then prepare the price change. Use when the user asks to reprice, win back the Buy Box, answer a price undercut or a hijacker, set minimum and maximum prices, change prices on several SKUs, or replace a repricer.
---

# Amazon repricing

Seller Central only. Nova reads the Buy Box once an hour: say "checked every hour", never "real time".

1. Pick the listings. If the user names none, call `query_listing_health` with `problems` `buyBoxLost`, `undercut` and `hijacker`, sorted by `severity`: each row gives the Buy Box owner and price, and the 90-day sales at stake. When `nobodyHolds` is true, no seller has the Buy Box at all: that is not a competitor taking it, so compare with the list price and recent prices before cutting. Work on one account and one marketplace at a time, 50 SKUs at most.
2. Call `get_listing_prices` for those SKUs: the standard price, any active sale price, the minimum and maximum prices the seller allows, and the offer currency.
3. Build a floor for each SKU from its real profit. Call `query_metrics` grouped by `sku` over the last 30 days (90 days for slow sellers) with `netSalesPerUnit`, `netProfitPerUnit`, `commissionFeePerUnit` and `cogsPerUnit`.
   - A SKU whose `cogsPerUnit` reads 0 has no cost of goods in Nova, so it has no floor: leave it out and offer to fill the costs (`get_setup` domain cogs, then `import_cogs`). Relay `cogsNotice` when the answer carries it: it can cover the whole account, not only these SKUs.
   - With S = Net Sales / Unit, N = Net Profit / Unit, r = Referral fee / Unit ÷ S and T = the profit per unit the seller wants to keep: floor = S − (N − T) ÷ (1 − r). Net Profit / Unit includes ad cost; use `contributionMargin2PerUnit` for N if the seller wants a floor before ads.
   - These figures are net of VAT. Where listing prices include VAT (UK and EU marketplaces), add the VAT rate to get the listing floor.
   - `query_metrics` answers in the organization's reporting currency. Pass `currency` only when the offer currency is one of the organization's currencies, or the call is refused; otherwise convert the floor and say which rate you used.
4. Agree the rules with the user before proposing prices. For example: match the Buy Box price when it is above the floor, never go under the floor, move towards the maximum when the seller holds the Buy Box alone, and raise rather than cut when stock is short (`query_inventory` days of cover). Nova does not check a price against cost, so the floor from step 3 is the only check: never skip it.
5. Show a table per SKU: current price, Buy Box price, floor, proposed price and the rule behind it. Propose `minPrice` at the floor and a `maxPrice`, so Amazon itself refuses any later price outside them.
6. When the user approves, call `update_listing_prices` with the offer `currency` and the amounts as Amazon holds them (tax included where the marketplace prices that way). It never writes: it returns a link, valid 15 minutes, where the user checks each line and confirms on Nova. Relay the lines marked `toTick` and the promotion notices.
7. After the user confirms, `get_listing_change_status` with the marketplace and SKU shows whether Amazon holds the new price (Nova re-reads it from 2 minutes to 72 hours after). The Buy Box result shows at the next hourly read of `query_listing_health`.

Coupons, deals, Business prices and quantity discounts are not listing prices: read promotions with `query_promotions`, and change the others in Seller Central.

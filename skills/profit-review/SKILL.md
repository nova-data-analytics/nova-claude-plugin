---
name: profit-review
description: Review Amazon profit and find the products that lose money. Use when the user asks about profitability, margins, net profit, fees, which products lose money, or wants a weekly or monthly business review.
---

# Amazon profit review

1. Pick the period. Default to the last full month and the month before for comparison; say which you used.
2. Call `query_metrics` by product for net sales, units, Amazon fees, ad spend, cost of goods and net profit, for both periods.
3. Check costs: if products sold without cost of goods, list them first, because their profit is overstated.
4. List the products with negative net profit, sorted by loss, with the line that makes the loss (fees, ads, refunds, cost of goods, storage).
5. Call `find_movers` on net profit between the two periods, then `explain_movement` on the two or three biggest moves to give the cause.
6. End with three actions at most, each tied to a figure, for example "cut ads on SKU X: ad spend is 41% of its sales".

Keep the answer short: one table of the losing products, one of the biggest moves, then the actions.

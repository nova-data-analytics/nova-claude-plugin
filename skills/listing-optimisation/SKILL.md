---
name: listing-optimisation
description: Improve an Amazon listing's title, bullet points and keywords from real search data, and apply the change. Use when the user asks to optimise, rewrite or fix a listing, product title, bullets, description or backend keywords.
---

# Amazon listing optimisation

1. Call `get_listing_content` for the SKU on one marketplace to read the current title, bullet points, description and search keywords.
2. Call `query_sqp` for the product to find the search queries with the most purchases and the ones where the product gets impressions but few clicks. Use `query_search_terms` for the queries that convert in ads.
3. Call `query_listing_health` for the SKU and marketplace: suppressed attributes, compliance warnings, missing content, a description in the wrong language or naming the wrong product. Call `query_reviews` for the star rating; review counts and the share of critical reviews exist on the US, CA, MX and BR marketplaces only. Nova holds no review text, so do not claim to know what customers complain about.
4. Propose the new title and bullets beside the current ones, and say which search queries each change targets. Respect Amazon's style rules for the category.
5. If the user approves, call `update_listing_content` without commit first and show the preview. Commit only after the user confirms. Then `get_listing_change_status` shows whether Amazon accepted the change.

Never change price, stock or offer details here: the tool refuses them. For prices, use `get_listing_prices` and `update_listing_prices`, which the user confirms on a Nova page.

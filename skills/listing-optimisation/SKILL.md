---
name: listing-optimisation
description: Improve an Amazon listing's title, bullet points and keywords from real search data, and apply the change. Use when the user asks to optimise, rewrite or fix a listing, product title, bullets, description or backend keywords.
---

# Amazon listing optimisation

1. Call `get_listing_content` for the SKU to read the current title, bullet points, description and search keywords.
2. Call `query_sqp` for the product to find the search queries with the most purchases and the ones where the product gets impressions but few clicks. Use `query_search_terms` for the queries that convert in ads.
3. Check `query_listing_health` and `query_reviews` for problems a rewrite should address, such as suppressed attributes or recurring complaints.
4. Propose the new title and bullets beside the current ones, and say which search queries each change targets. Respect Amazon's style rules for the category.
5. If the user approves, call `update_listing_content` without commit first and show the preview. Commit only after the user confirms. Then `get_listing_change_status` shows whether Amazon accepted the change.

Never change price, stock or offer details here: the tool refuses them. For prices, use `get_listing_prices` and `update_listing_prices`, which the user confirms on a Nova page.

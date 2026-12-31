# Nova for Amazon

Run your Amazon business from Antigravity. Nova for Amazon connects your agent to your own Amazon Seller Central and Vendor Central data, and its skills teach it how to review profit, ads, stock and listings the way an Amazon operator would.

## Use it

1. Install the plugin. The first time Nova's tools run, Antigravity opens the Nova sign-in page in your browser: sign in with your Nova account. You need a Nova account with an Amazon account connected; a free trial is available at [novadata.io](https://novadata.io).
2. Ask a question in plain words, for example:
   - "Which of my products lost money last month, and why?"
   - "Where am I wasting ad spend this week?"
   - "Which products will run out of stock in the next 30 days?"
   - "Rewrite the title and bullets of my best seller from what shoppers search for."

The skills cover a profit review, an ads review, a stock check, listing optimisation and repricing. Each figure comes from Nova's tools; the agent does not estimate numbers. You can also run a skill directly: /profit-review, /ads-review, /stock-check, /listing-optimisation, /repricing.

## What it reads and changes

Most tools only read your data. Some tools write, and every write shows a preview first and waits for your approval:

- Nova settings: product costs, stock planning settings, FBM shipping costs, VAT categories, TACoS targets, product tags and business plans. An import can overwrite values you entered; deleting a business plan is permanent.
- Amazon listings: listing content (title, bullet points, description, search keywords and other attributes), including removing an attribute.
- Prices and Amazon Ads: price changes and Sponsored Products changes (bids, daily budgets, states, negative keywords) are prepared in the conversation and confirmed by you on a Nova page before anything is sent to Amazon. Ads changes change what you spend.
- Chart notes on your Nova charts.

No tool sends messages, makes payments or changes who can access your account.

## Data

The plugin itself stores nothing and runs no code on your machine. The Nova MCP server (mcp.novadata.io) receives your questions' tool calls, reads your data from your Nova account and, when you approve a change, sends it to Amazon through Amazon's APIs. See the [privacy policy](https://novadata.io/privacy-policy).

## Support

contact@novadata.io

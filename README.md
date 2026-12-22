# Grok Bot for e-commerce

Bot templates, prompts and approval rules for running an online store with AI agents. Written by an Amazon seller, for people who sell on Amazon, Shopify or their own site.

## What's inside

| File | Use it when |
| --- | --- |
| [bots.md](bots.md) | You want a ready-made Grok Bot and a first test to run on it |
| [prompts/purchasing-review.md](prompts/purchasing-review.md) | You compare supplier quotes |
| [prompts/inventory.md](prompts/inventory.md) | You need to know what runs out before the next shipment |
| [prompts/ads.md](prompts/ads.md) | A campaign looks profitable and you want to be sure |
| [prompts/support.md](prompts/support.md) | Refunds are rising and you want the cause |
| [prompts/weekly-operations.md](prompts/weekly-operations.md) | You want one list of decisions for the week |
| [prompts/competitor-reviews.md](prompts/competitor-reviews.md) | You plan a product and want to learn from 1-star reviews |
| [prompts/campaign-draft.md](prompts/campaign-draft.md) | You need ad copy that sticks to the facts |
| [approval-checklist.md](approval-checklist.md) | Before any bot gets access to your store |

## Try it in 10 minutes

1. Take two old supplier quotes and remove anything private.
2. Open a fresh chat and paste the first prompt from [purchasing-review.md](prompts/purchasing-review.md).
3. Delete the freight line from one quote and run it again.

A good reviewer writes `UNKNOWN` and holds the order. If it fills in a zero, don't let it near your purchasing.

## Why the freight line matters

You're buying 2,000 identical units.

| | Goods | Freight | Delivered |
| --- | --- | --- | --- |
| Supplier A | $10,000 | included | **$10,000** |
| Supplier B | $9,600 | blank, later $620 | **$10,220** |

The spreadsheet says B saves you $400. B actually costs you $220 more. (Example numbers, to show the math.)

## Full guides on X

- [7 AI agents for an e-commerce team](https://x.com/MichaelAetherAI/status/2132942899214201037)
- [8 Grok Bots for ecommerce and how I'd test them](https://x.com/MichaelAetherAI/status/2130368783827013851)

Found a bot that broke, or a prompt that needs a fix? [Open an issue](../../issues) or tell me on X: [@MichaelAetherAI](https://x.com/MichaelAetherAI).

---

Independent project, not affiliated with or endorsed by xAI. The bots are public templates made by their own authors. Check permissions before you connect an account.

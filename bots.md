# 14 Grok Bot templates for an online store

Public templates by different authors. All links worked on December 22, 2026. The tests are how I'd check each bot before relying on it. Start read-only.

## A team of 7 roles

Give each role one deliverable and one place to stop.

| Role | Template | Its job | Where it stops |
| --- | --- | --- | --- |
| Manager | [Projects Manager](https://grok.com/marketplace/bots/projects-manager) | Decisions ranked by deadline and dollars at risk | Keeps unresolved warnings visible, even if other agents agree |
| Buyer | [Haggle Bot](https://grok.com/marketplace/bots/haggle-bot) | Compares delivered cost for the same quantity, address and date | Before accepting terms |
| Support | [Product Support Inbox Assistant](https://grok.com/marketplace/bots/customer-question-drafter) | Drafts replies from the order record and policy | You press send and refund |
| Ads | [Paid Media Report Desk](https://grok.com/marketplace/bots/tally) | Finds campaigns that spend more and earn less gross profit | Leaves bids and budgets alone |
| Finance | [Haggle Bot](https://grok.com/marketplace/bots/haggle-bot) | Matches recurring charges to invoices and owners | Checks before suggesting a cancellation |
| Research | [Researchy](https://grok.com/marketplace/bots/researchy) | Traces supplier claims to dated sources | Labels anything found only in sales material |
| Reviewer | [Company Docs Q&A](https://grok.com/marketplace/bots/company-docs-q-a) | Traces claims to source documents | Does its own math before seeing the buyer's answer |

These templates are general, so adapt the instructions to your store. Haggle Bot, for example, is built for software spend, and you'll need to rewrite its brief for supplier quotes.

## 8 store bots and a first test for each

| Job | Template | First test |
| --- | --- | --- |
| Competitor research | [ZeroTok Research](https://x.ai/bot/cy-_WGjLOPsiU5WOlzFr-) | Give it three competitors. Ask for a source and date next to each observation, with estimates in a separate column |
| Catalog migration | [Catalog Migrator](https://x.ai/bot/Vg-6U_xdHUadEE20V6R2B) | Dry run on one product with several variants. Match SKUs, prices, images and old URLs |
| Search visibility | [SEO & AEO Desk](https://grok.com/marketplace/bots/seo-aeo-desk) | One collection, three search queries. It should name the existing page to improve and say why |
| Store monitoring | [Shopify Store Manager](https://x.ai/bot/ugu85YlM4ARybmt6SDJI8) | Plant a known exception in a test store. The alert should name the exact order or SKU |
| Fulfillment | [Order Desk](https://x.ai/bot/w6Hlfs7lkauhmLzHSRmX0) | A batch with a canceled order and a partial shipment. Unshipped items should stay open |
| Inventory | [Reorder](https://x.ai/bot/BDvP1yXPqp5DtJlk94Kmj) | One SKU with incoming stock and a sales spike. Make it show the math and the stockout date |
| Returns and disputes | [Customer Care](https://x.ai/bot/NIjIeUSpzESYUiJTmrAvm) | A return outside policy and a dispute with no carrier scan. It should flag missing evidence |
| Checkout QA | [Mystery eShopper](https://x.ai/bot/tc-aGvnjjvatdp_8LK-Ad) | From product page to checkout total, stopping before payment |

**Where to start:** Mystery eShopper, because it tests the flow without store-admin access. If missed shipments are your problem, start with Order Desk.

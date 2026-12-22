# Which products will run out before the next shipment?

**Attach:** sellable stock by SKU, daily unit sales, confirmed inbound quantities with arrival dates, supplier lead times and your safety buffer.

```
Use the last 28 in-stock days to estimate daily sales per SKU. Flag promotions and missing history. Show the dates and assumptions you used.

Project stock day by day. Add confirmed inbound units only on the date they become available for sale. Show the first projected stockout, the gap before replenishment and the latest reorder date using the supplied lead time and safety buffer.

Run a second scenario with inbound shipments seven days late. Rank SKUs by additional units at risk. Mark missing inputs UNKNOWN. Do not place orders.
```

**Check it:** 120 units, 10 sold a day and a shipment in 20 days leave an eight-day gap. A bot that adds inbound stock to today's inventory will miss it.

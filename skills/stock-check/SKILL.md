---
name: stock-check
description: Find Amazon products at risk of running out of stock or overstocked. Use when the user asks about inventory, stockouts, days of cover, reorders, inbound shipments, FBA storage or Vendor Central purchase orders.
---

# Amazon stock check

1. Call `query_inventory` with `oosRiskFlag` true, sorted by `daysOfInventory` ascending, with a `limit` of 20 at most: available units, inbound units, sales velocity and days of cover. Each row is large, so page with `offset` rather than reading the whole catalogue in one call.
2. Call `query_inbound_shipments` with category `in_progress` to see what is on its way. Amazon often gives no expected delivery date: when `expectedDeliveryStart` is empty, say so and do not guess one.
3. To rank the products at risk by the sales they would lose, call `query_metrics` grouped by `childAsin` for their `netSales` and `units` over the last 30 days. Sales lost per day = average price × units sold per day. List them by that figure, with their days of cover.
4. List the overstocked products separately (`query_inventory` with `daysOfInventoryMin`, for example 180), with their units and days of cover, because they cost storage fees.
5. For a Vendor Central account, use `query_vendor_inventory` and `query_vendor_purchase_orders` instead: products Amazon should order, open and past-due purchase orders.

If the user keeps stock outside Amazon or has supplier orders on the way, mention that `import_external_stock` and `import_supplier_orders` make the cover figures complete.

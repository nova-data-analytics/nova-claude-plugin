---
name: stock-check
description: Find Amazon products at risk of running out of stock or overstocked. Use when the user asks about inventory, stockouts, days of cover, reorders, inbound shipments, FBA storage or Vendor Central purchase orders.
---

# Amazon stock check

1. Call `query_inventory` for the products of the account: available units, inbound units, sales velocity and days of cover.
2. Call `query_inbound_shipments` to see what is on its way and when it should arrive.
3. List the products that will run out before their inbound stock arrives, sorted by the sales they would lose per day, with their days of cover.
4. List the overstocked products separately, with their units and days of cover, because they cost storage fees.
5. For a Vendor Central account, use `query_vendor_inventory` and `query_vendor_purchase_orders` instead: products Amazon should order, open and past-due purchase orders.

If the user keeps stock outside Amazon or has supplier orders on the way, mention that `import_external_stock` and `import_supplier_orders` make the cover figures complete.

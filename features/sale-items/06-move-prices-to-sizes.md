# 06 — Move existing prices into a "Regular" size

## Summary

Prices that exist today are stored on `StockItem` (Finished recipes, prepared items and raw items added to the POS). After the upgrade every price lives in a size (Q8). A one-time tenant script gives each such item a **"Regular"** size with its current price, so nothing has to be re-entered and the list looks the same as before.

## Prerequisites

- **Data.** `SaleItemSize`, `SaleItemSizeLine` created. Script `RMS_API/specs/sale-items/TENANT_sizes_migrate.sql` **NEW**.
- **Depends on.** [02](./02-edit-selling-fields.md) (default size, D19).

## Actors & preconditions

The person running the SQL scripts in SSMS on each tenant DB, after the size tables exist.

## Main flow

1. **Which items.** For each company, the script takes every listed item (D18) and every raw / Semi-Finished item that has `SaleType` set (if that column exists), where `SalesPrice` or `AddOnPrice` is set and the item has no active size.
2. **What it creates.** One size per item:
   - name "Regular";
   - sold as = `SaleType`, or Menu if that column is missing or NULL;
   - price = `SalesPrice`, add-on price = `AddOnPrice` (if that column exists);
   - sort order 1;
   - one uses line as D19.
3. **Running it again** creates nothing more (items that have sizes are skipped).
4. **Output.** It prints how many sizes it created per company.

## Alternative flows

- **Batch recipe with a price.** It gets the Regular size with no uses line and is reported as "needs uses: {name}", so the manager adds outputs in Sale Items.
- **Price on an item that is not a sale item** (e.g. a raw item with an old price and no `SaleType`). It is left alone and reported as "skipped: {name}".

## Acceptance criteria

1. **Finished recipe.** FULL with `SalesPrice` 150 gets Regular ₹150 using 1 Plate of FULL. Sale Items shows ₹150.00, ₹57.83, 38.6%, the same as before.
2. **Add-on fields.** A prepared item with `SaleType` Both and add-on price ₹60 gets one size Both ₹70 / ₹60.
3. **Re-runnable.** A second run creates no rows.
4. **Untouched data.** `StockItem` values are not changed by the script.

## Platform notes

### RMS API
Not touched.

### Data — Tenant DB
Reads `StockItem` (`SalesPrice`, `AddOnPrice`, `SaleType` when present), `RecipeOutput`; writes `SaleItemSize`, `SaleItemSizeLine`.

### Data — Central DB
Not touched.

### Integrations
Not touched.

### Admin dashboard
Not touched.

## Configuration
None.

## Out of scope
- Moving prices of items that are not sale items.

## Open questions
None.

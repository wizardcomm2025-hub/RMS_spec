# 01 — See sale items with food cost

## Summary

A manager opens **POS Configuration → Sale Items** and sees everything the POS sells, one row per item.
- A one-size item shows its price, food cost, food-cost % and margin.
- An item with several sizes shows "{n} sizes" and its price range, and expands to show each size with its own figures.

Expensive plates stand out at once. The list can be filtered and exported to CSV.

## Prerequisites

- **Backend.** `GetSaleItemList` live (see [`api-contract.md`](./api-contract.md)).
- **Data.** `SaleItemSize`, `SaleItemSizeLine`; `fn_SaleItems`, `Sp_GetSaleItems` (see [`data-model.md`](./data-model.md)).
- **Central.** Menu `pos_configurations.sale_item` and permissions (D7).
- **Depends on.** Recipe, Batch Production.

## Actors & preconditions

A company user with `viewlist_sale_item`.

## Main flow

1. **What is listed (D28).** Only items that have been added to the POS, i.e. that have at least one active size, of every kind: Recipe, Batch, Prepared item, Stock item, Sale-only. The list shows 25 rows per page, sorted by menu section then name, with a total.
2. **Columns.**
   - **Item:** the name, with a caption showing the kind (Recipe / Batch / Prepared item / Stock item / Sale-only, D26) and, for several sizes, "· 3 sizes".
   - **Menu section.**
   - **Sold as:** the size's chip for a one-size item, "—" for several.
   - **Price:** the size's price, or "₹90.00 – ₹550.00".
   - **Add-on price.**
   - **Food cost**, **Food-cost %** and **Margin:** one size's figures, or "—" when there are several.
   - **Status:** On POS / No price yet (a size left without a price).
   - **Actions:** Edit, and the ⋯ menu with **Remove from POS** (or **Delete** for a sale-only item) ([04](./04-add-raw-or-semi-finished.md)).
3. **Expanding a row.** A row with several sizes has an expand arrow. Expanded, each size is a sub-row with its name, sold as, price, add-on, food cost, %, margin and status. Clicking a size opens Edit at that size ([02](./02-edit-selling-fields.md)).
4. **Filters (on the server).**
   - Search matches item name, alias and size name.
   - Menu section.
   - Sold as matches any size.
   - Status.
   - Kind: Recipe / Batch / Prepared item / Stock item / Sale-only.

   The header has one **＋ Add sale item** button ([04](./04-add-raw-or-semi-finished.md), [07](./07-new-sale-item.md)).
5. **Export CSV** downloads one line per size for every row matching the filters (D8).

## Alternative flows

- **Nothing on the POS yet.** "Nothing on the POS yet. Add the dishes, items and combos you sell." with **＋ Add sale item**.
- **No match.** "No sale items match these filters." with Clear filters.
- **Load error.** "We couldn't load your sale items. Check your connection and try again." with Retry.
- **No permission.** Menu hidden; page shows the no-permission state.

## Acceptance criteria

1. **Finished recipe, one size.** FULL (0.3 kg rice + 2 chicken + 1 aloo) has a Regular size at ₹150 using 1 Plate of itself. It shows food cost ₹57.83, 38.6% and margin ₹92.17.
2. **POS unit conversion.** GRAVY-KG is sold per Plate with conversion 4 and costs ₹300 / kg. Its default size uses 0.25 kg, so it shows food cost ₹75.00.
3. **Several sizes.** BATCH with three sizes shows "Batch · 3 sizes", "₹90.00 – ₹550.00" and "—" in the cost columns. Expanded, it shows each size's figures.
4. **Never listed.** Items that haven't been added (a new recipe, PANEER before it is added), inactive items and deleted items never appear.
5. **No price.** An added item whose sizes have no price shows "No price yet" and blank %, margin.
6. **CSV.** The CSV has every size of every filtered row, not just the page.
7. **Company isolation.** Another company's items never appear.
8. **Layout.** The screen follows `UI_UX_STANDARDS.md` §12 at 360–1920 px with all feedback states.

## Platform notes

### RMS API
`POST /Setting/GetSaleItemList` (`viewlist_sale_item`), `[CompanyAuthorize]`, company from the token.

### Data — Tenant DB
`StockItem`, `InventoryType`, `MenuSection`, `RecipeOutput` (batch recipes), `SaleItemSize`, `SaleItemSizeLine`; `fn_GetItemUnitCost`.

### Data — Central DB
Menu row and plan rows (D7).

### Integrations
Not touched.

### Admin dashboard
Route `/admin/sale-item`. Layout in [`ui-ux.md`](./ui-ux.md) §1.

## Configuration
None.

## Out of scope
- Cost history over time.

## Open questions
None.

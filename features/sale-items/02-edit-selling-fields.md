# 02 — Set an item's price and sizes

## Summary

**Edit** on a sale item opens one dialog with the item's menu section, veg and its **sizes**.

- **One size.** The dialog looks like a plain price form: Sold as, Price, Add-on price. The size name and "uses" stay folded away.
- **More servings.** **＋ Add serving** adds a second serving; each serving shows its name and what it uses (D34: a size is called a serving on screen).

Food cost, food-cost % and margin update live per size. This is the only place selling fields are edited (Q2).

## Prerequisites

- **Backend.** `GetSaleItemDetail`, `SaveSaleItem` live.
- **Data.** `Sp_GetSaleItemDetail`, `Sp_SaveSaleItem`; `SaleItemSize`, `SaleItemSizeLine`.
- **Depends on.** [01](./01-view-sale-items.md).

## Actors & preconditions

A company user with `edit_sale_item`. The item is listed (D28) or is being added ([04](./04-add-raw-or-semi-finished.md), [07](./07-new-sale-item.md)). For a sale-only item the dialog also shows its **Name** field (D30).

## Main flow

1. **Edit** opens "Edit sale item — Paneer Tikka" (caption "Recipe · cost ₹74.10 per Plate"). At the top are Menu section (`SearchableSelect`) and Veg / Non-veg with food marks. Below is the **Sizes and prices** table ([`ui-ux.md`](./ui-ux.md) §2).
2. **Each row is one size:** Size, Sold as (Menu item / Add-on only / Menu + add-on), the prices that apply, One serving uses (qty + unit), and live Food cost, Food % and Margin.
   - An item with no sizes starts with one row: the name "Regular" using 1 POS unit of itself (D19).
   - A batch row starts with **Choose what one serving uses** instead.
3. **＋ Add serving** adds a row whose uses are copied from the first row, so Half = Full with a smaller quantity. Names fill in (D34): a lone "Regular" becomes "Full" and the new row "Half"; later rows "Serving 3", "Serving 4".
   - Choosing Add-on only or Menu + add-on on any row adds the Add-on price column (D27).
4. **Save.**
   - The server checks: permission, item (company's, D18), edit token, sizes (D20), values (D2), menu section and lines.
   - Then it saves the menu section, veg and all sizes (D22) and mirrors the first size's price to `StockItem.SalesPrice` (D21).
   - Message "Sale item saved".

## Worked example — Paneer Tikka (Finished recipe, ₹74.10 per Plate)

| Size | Sold as | Price | Uses | Food cost | Food % | Margin |
|---|---|---|---|---|---|---|
| Full plate | Menu | ₹220 | Paneer Tikka 1 Plate | ₹74.10 | 33.7% | ₹145.90 |
| Half plate | Menu | ₹130 | Paneer Tikka 0.5 Plate | ₹37.05 | 28.5% | ₹92.95 |

## Alternative flows

- **Sizes.** "Add at least one size" · "An item can have at most 10 sizes".
- **Name.** "Name each serving" · "Use up to 50 characters" · "Half plate is already a serving of this item".
- **Uses.**
  - "Add at least one line to Half plate"
  - "A size can have at most 20 lines"
  - "Enter a quantity above 0 for Biryani rice"
  - "Biryani rice is listed twice in Half plate"
  - "One or more items are not available" (other company, inactive, batch recipe)
- **Price.** "Enter a price of 0 or more" (negative, over the limit, more than 2 decimals).
- **Add-on price missing.** "Enter the add-on price" (Add-on only or Menu + add-on).
- **No menu price on a Menu item size.** Allowed; the size shows "No price yet".
- **Sold as.** "Choose how Half plate is sold" (value not Menu / AddOn / Both).
- **Menu section.** "Menu section not found".
- **Not sellable.** "Item not found" (other company, inactive, deleted, stock item not added).
- **Stale.** "This item was changed by someone else. Reload and try again."
- **No permission.** "You don't have permission to perform this action."
- **Close with changes.** "Discard changes?" prompt.

## Acceptance criteria

1. **Worked example.** Paneer Tikka saves two sizes; the list shows "Recipe · 2 sizes", "₹130.00 – ₹220.00", and the sub-rows with the costs above.
2. **Units.** A size line entered as 0.5 Plate is stored in the recipe's main unit (0.5 ÷ conversion).
3. **Price mirror.** After the save, `StockItem.SalesPrice` = 220.00, the first size's price (D21).
4. **Removing a size.** Removing Half plate and saving switches it off (`IsActive = 0`); the row shows one size again.
5. **Add-on sizes.**
   - Chicken piece: one size, Sold as Both, ₹70 / add-on ₹60 → saved; the list shows both prices.
   - Spice "Mild": one size, Sold as Add-on, add-on price 0 → On POS.
6. **Untouched fields.** A save never touches the item's name, unit, ingredients, cost or stock.
7. **Refusals.** A stale token or another company's id is refused; nothing changes.
8. **Over-posting.** Over-posted fields (name, cost, type, company, food cost) are ignored; the server works out cost.

## Platform notes

### RMS API
`POST /Setting/GetSaleItemDetail` (`viewlist_sale_item`), `POST /Setting/SaveSaleItem` (`edit_sale_item`).

### Data — Tenant DB
`StockItem` (`MenuSectionId`, `PureVeg`, `SalesPrice` mirror, `UpdatedAt`, `UpdatedBy`), `SaleItemSize`, `SaleItemSizeLine`.

### Data — Central DB
Not touched.

### Integrations
PosPro reads `StockItem.SalesPrice` as today (D21); per-size variants are sent in phase 3.

### Admin dashboard
Dialog on `/admin/sale-item`. Layout in [`ui-ux.md`](./ui-ux.md) §2.

## Configuration
None.

## Out of scope
- Bulk price changes — TBD.

## Open questions
None.

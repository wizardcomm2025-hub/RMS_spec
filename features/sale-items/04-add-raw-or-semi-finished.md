# 04 — Add an existing item to the POS, or remove it

## Summary

Nothing is on Sale Items until you add it (Q9). **＋ Add sale item → Sell an existing item** finds any item that isn't on the POS yet: a Finished or Semi-Finished recipe, a batch, a prepared item or a raw material. It opens the same Edit dialog as every sale item ([02](./02-edit-selling-fields.md)), and saving puts the item on the list. **Remove from POS** takes any item off again. A brand-new dish or combo is created instead ([07](./07-new-sale-item.md)).

## Prerequisites

- **Backend.** `GetSaleItemCandidates`, `GetSaleItemDetail` (`candidate: true`), `SaveSaleItem`, `RemoveSaleItem` (see [`api-contract.md`](./api-contract.md)).
- **Data.** `Sp_GetSaleItemCandidates`, `Sp_GetSaleItemDetail`, `Sp_SaveSaleItem`, `Sp_RemoveSaleItem`.
- **Depends on.** [01](./01-view-sale-items.md), [02](./02-edit-selling-fields.md).

## Actors & preconditions

A company user with `edit_sale_item`.

## Main flow

1. **＋ Add sale item** opens a small dialog with two choices: **Sell an existing item** (default) and **Create a new item / combo** ([07](./07-new-sale-item.md)).
2. **Sell an existing item** shows one `SearchableSelect` of the candidates (D31), grouped **Recipe · Batch · Prepared item · Stock item**. Each option has a caption with its unit, e.g. "Paneer Tikka · Plate" or "Coke · Bottle".
3. **Next** opens the Edit dialog with the default size (D19): Paneer Tikka uses 1 Plate of itself, and a batch has no uses line yet.
   - Semi-Finished items sold in bulk show the note "Sold per {unit}. Add sizes to sell smaller amounts, e.g. 100 ml."
4. **Save** stores the sizes and the item appears on the list. Message "Sale item saved".
5. **Remove from POS** is in the row's ⋯ menu for every inventory item (D29).
   - Confirm: "Remove {name} from the POS? Its sizes, price and menu section are cleared. The item stays in {Recipe / Prepared Items / Raw Material}."
   - The server switches off its sizes and clears `SalesPrice` and `MenuSectionId`. Message "Removed from the POS". The item can be added again later.
6. **Shortcut (D32).** In the Recipe and Prepared Item dialogs, "Not on the POS yet — add it in **Sale Items**" opens Sale Items with Add sale item open and that item picked.

## Alternative flows

- **Nothing to add.** "Every item is already on the POS — or create a new item / combo."
- **Not found / other company / inactive / already on the POS.** "Item not found".
- **Stale.** "This item was changed by someone else. Reload and try again."
- **No permission.** The button and menu are hidden; the API returns the permission message.

## Acceptance criteria

1. **A new recipe isn't listed.** A newly created Finished recipe "Veg Pulao" doesn't appear until it is added; then it appears with Kind "Recipe".
2. **Adding a raw item.** COKE (raw, last purchase ₹22 per bottle), added and priced at ₹40, is listed with food cost ₹22.00, 55.0%, margin ₹18.00 and Kind "Stock item".
3. **Selling a bulk item in sizes.** RAITA-L (₹70.60 / L) with a size "Bowl" using 100 ml at ₹30 shows food cost ₹7.06, 23.5%, margin ₹22.94.
4. **Picker contents.** The picker never offers items already on the POS, inactive or deleted items, sale-only items or another company's items.
5. **Removing any kind.** Removing FULL (a Finished recipe) switches off its sizes; FULL disappears from Sale Items, is unchanged in Recipe, and is offered again by the picker.
6. **Shortcut.** The Recipe dialog link opens Sale Items with Add sale item open and the recipe picked.
7. **Raw Material save.** A Raw Material save after the price was set keeps it (D10).

## Platform notes

### RMS API
`POST /Setting/GetSaleItemCandidates`, `POST /Setting/RemoveSaleItem` (`edit_sale_item`); `GetSaleItemDetail` with `candidate: true`; `SaveSaleItem` adds the item.

### Data — Tenant DB
`StockItem` (`SalesPrice`, `MenuSectionId`, `PureVeg`), `SaleItemSize`, `SaleItemSizeLine`.

### Data — Central DB
Not touched.

### Integrations
Not touched (PosPro mapping as today).

### Admin dashboard
`/admin/sale-item`: header button, Add sale item dialog, row menu; `?add={id}` opens the dialog with the item picked.

## Configuration
None.

## Out of scope
- None beyond the feature's.

## Open questions
None.

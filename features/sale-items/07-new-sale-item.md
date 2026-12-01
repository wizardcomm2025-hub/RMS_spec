# 07 — Create a new sale item or combo

## Summary

A manager wants to sell something that isn't an inventory item, such as a dish name or a combo, without creating a fake recipe.

**＋ Add sale item → Create a new item / combo** asks for a name, e.g. "Special Chicken Biryani". It then opens the usual Edit dialog, where each size says what one serving uses from other items (biryani rice 300 g + chicken 3 + egg 1 + raita 100 ml) and its price.

The item is **sale-only** (Q10): it has no stock and is never produced, and it never shows in Recipe, Production, Raw Material, stock screens or ingredient pickers. When it is sold (phase 4), stock comes off the items its size uses.

## Prerequisites

- **Backend.** `SaveSaleItem` with `newItemName` (see [`api-contract.md`](./api-contract.md)).
- **Data.** Table `SaleOnlyItem` **NEW**, view `vw_SellableItem` **NEW**; `Sp_SaveSaleItem` creates the item (D33).
- **Depends on.** [02](./02-edit-selling-fields.md).

## Actors & preconditions

A company user with `edit_sale_item`.

## Main flow

1. **＋ Add sale item → Create a new item / combo** → **Name** * (e.g. Special Chicken Biryani) → **Next**.
2. The Edit dialog opens titled "New sale item — Special Chicken Biryani", caption "Sale-only".
   - **Name:** an editable field at the top, next to Menu section and Veg / Non-veg.
   - **Sizes table:** one empty row with **Choose what one serving uses**. The item has no unit of its own, so the default line is empty (D19).
3. Fill the row: size (optional with one size), Sold as, Price, and the uses panel with any items (prepared items first if picked from a batch, then raw / Semi-Finished / Finished recipes). Add more sizes if needed (Regular / Large).
4. **Save.**
   - In one transaction, the server creates the `SaleOnlyItem` row (unit "Nos") and its sizes and lines.
   - Message "Sale item saved".
   - The list shows it with Kind "Sale-only".
5. **Edit later** works like any sale item; the name stays editable (D30).
6. **Delete.** Its row menu has **Delete** instead of Remove from POS (D29). The item and its sizes are switched off and it leaves its add-on groups.

## Worked example — Special Chicken Biryani (₹220)

| Uses | Qty | Unit cost | Cost |
|---|---|---|---|
| Biryani rice (prepared item) | 0.300 kg | ₹61.60 / kg | ₹18.48 |
| Biryani chicken piece | 3 | ₹17.11 | ₹51.33 |
| Boiled egg | 1 | ₹6.21 | ₹6.21 |
| Raita (Semi-Finished) | 0.100 L | ₹70.60 / L | ₹7.06 |
| **Food cost** | | | **₹83.08** · 37.8% · margin ₹136.92 |

Combo example: "Biryani + Coke" ₹199 uses Biryani rice 0.3 kg, chicken 2, aloo 1 and Coke 1 Bottle.

## Alternative flows

- **Name.** "Enter a name" · "Use up to 100 characters" · "Special Chicken Biryani already exists".
- **No uses.** "Add at least one line to Regular" (a sale-only item always needs uses).
- **Bad line.** "One or more items are not available" (a batch recipe, another sale-only item, inactive, another company).
- Other messages as in [02](./02-edit-selling-fields.md).

## Acceptance criteria

1. **Worked example.** It saves; Sale Items lists "Special Chicken Biryani · Sale-only", ₹220.00, ₹83.08, 37.8%, ₹136.92.
2. **Hidden from inventory.** The item never appears in Recipe, Raw Material, Production, Purchase Order, Requisition, Transfer, Wastage, Stock Check, the stock reports or any ingredient picker (it isn't a `StockItem`, D33).
3. **Not an ingredient.** It can't be a uses line of another sale item and isn't offered as one.
4. **Add-on groups.** It can be an add-on option (when sold as Add-on only / Menu + add-on) and can have groups offered on it.
5. **Delete.** It disappears from Sale Items and its add-on groups; the name can be used again.
6. **Company isolation.** Another company never sees it; its name can repeat across companies.

## Platform notes

### RMS API
`SaveSaleItem` with `stockItemId` empty and `newItemName`; `RemoveSaleItem` deletes a sale-only item.

### Data — Tenant DB
`SaleOnlyItem` **NEW**, `vw_SellableItem` **NEW**, `SaleItemSize`, `SaleItemSizeLine`, `AddOnGroupItem` / `AddOnGroupOption` (cleaned up on delete).

### Data — Central DB
Not touched.

### Integrations
POS item mapping can map it like any item (its `StockItemId`).

### Admin dashboard
`/admin/sale-item`: Add sale item dialog (second choice), Edit dialog with a Name field for sale-only items.

## Configuration
None.

## Out of scope
- Selling something with no uses at all (e.g. a service charge): it needs at least one line. To be decided later.
- Stock deduction on sale (phase 4).

## Open questions
None.

# 05 — Sell one cooked batch in several sizes

## Summary

The kitchen cooks one handi of Chicken Dum Biryani, and the POS sells it as Full plate, Half plate and Family pack. The batch recipe is listed on Sale Items as a **Batch**. In its Edit dialog ([02](./02-edit-selling-fields.md)) each size picks what it uses from the batch's outputs, e.g. Full plate = 0.3 kg rice + 2 chicken + 1 aloo + 1 egg. Every size sells from the same production: no extra recipes, and nothing new appears in Production.

## Prerequisites

- **Backend.** As [02](./02-edit-selling-fields.md).
- **Data.** `SaleItemSize`, `SaleItemSizeLine`; `RecipeOutput` for the batch's outputs.
- **Depends on.** Batch Production (batch recipes and outputs), [01](./01-view-sale-items.md), [02](./02-edit-selling-fields.md).

## Actors & preconditions

A company user with `edit_sale_item`.

## Main flow

1. **Add it.** **＋ Add sale item** → *Sell an existing item* → "Chicken Dum Biryani batch" (grouped under Batch, D31). It is listed (caption "Batch") once saved.
2. The dialog opens with one empty size and no uses line (D19). The uses Item picker lists the batch's outputs first (group "From this batch"), then "Other items" (e.g. Boiled egg).
3. **Fill in the sizes.** The manager renames Regular to Full plate, sets ₹150 and adds its uses. **＋ Add size** adds Half plate and Family pack; their uses are copied from Full plate and the quantities are edited.
4. **Save** → "Sale item saved". The row shows "Batch · 3 sizes", "₹90.00 – ₹550.00", On POS. Expanded, it shows each size's cost.

## Worked example

Batch: Chicken Dum Biryani batch. Outputs: Biryani rice ₹61.60 / kg, chicken piece ₹17.11, aloo ₹5.13. Other item: boiled egg ₹6.21.

| Size | Price | Uses | Food cost | Food % | Margin |
|---|---|---|---|---|---|
| Full plate | ₹150 | rice 0.300 kg · chicken 2 · aloo 1 · egg 1 | ₹64.04 | 42.7% | ₹85.96 |
| Half plate | ₹90 | rice 0.150 kg · chicken 1 · aloo 1 | ₹31.48 | 35.0% | ₹58.52 |
| Family pack | ₹550 | rice 1.200 kg · chicken 8 · aloo 4 · egg 4 | ₹256.16 | 46.6% | ₹293.84 |

## Alternative flows

- **No uses line.** "Add at least one line to Full plate" (a Batch has no default line).
- **The batch itself as a line.** Refused: "One or more items are not available" (D20; use its outputs).
- Other messages as in [02](./02-edit-selling-fields.md).

## Acceptance criteria

1. **Worked example.** The worked example saves three sizes; the list and sub-rows show the figures above.
2. **Nothing new elsewhere.** Nothing is added to Recipe or Production; the batch recipe is still produced as one handi.
3. **Units.** 300 g entered on a line is stored as 0.300 kg.
4. **Picker order.** The Item picker shows the batch's outputs before other items.
5. **Price mirror.** `StockItem.SalesPrice` of the batch recipe = 150.00 (D21).
6. **Phone layout.** At 360 px the row is a card with its sizes listed; the dialog is full screen with uses lines as cards.

## Platform notes

### RMS API
As [02](./02-edit-selling-fields.md).

### Data — Tenant DB
`SaleItemSize`, `SaleItemSizeLine`, `RecipeOutput`, `StockItem`; `fn_GetItemUnitCost` (prepared item: last production cost).

### Data — Central DB
Not touched.

### Integrations
PosPro variant id per size; sent in phase 3.

### Admin dashboard
`/admin/sale-item`. Layout in [`ui-ux.md`](./ui-ux.md) §1–2.

## Configuration
None.

## Out of scope
- Stock deduction when a size is sold (phase 4 uses the uses lines).
- Add-on groups (phase 3).

## Open questions
None.

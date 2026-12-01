# 03 — Selling fields leave the Recipe and Prepared Item dialogs

## Summary

Price, menu section and veg are no longer edited in the Recipe dialog (Finished recipes) or the Prepared Item dialog. Both show a read-only line with where the item sells and a link to Sale Items. A Finished recipe can be saved without a price or menu section; it shows "No price yet" on Sale Items until one is set.

## Prerequisites

- **Backend.** `AddEditRecipeItem` and `AddEditBatchOutput` accept `keepSelling`.
- **Data.** `SP_AddEditRecipeItem` and `Sp_SaveBatchOutput` take `@KeepSelling`.
- **Depends on.** [02](./02-edit-selling-fields.md).

## Actors & preconditions

Users with Recipe or Prepared Item rights, as today.

## Main flow

1. Recipe dialog, Finished type: the **Selling on POS** section keeps POS UOM, Conversion, Converted Qty and Image. Price and Menu section are gone; Veg / Non-Veg is gone from the details. In their place: "Sold at ₹150.00 · Main Course · Veg — edit in Sale Items", "Sold in 3 sizes, ₹90.00 – ₹550.00 · Main Course — edit in Sale Items", or "Not on the POS yet — set a price in Sale Items", with **Sale Items** as a link.
2. Prepared Item dialog: the **Selling on the POS** part is replaced by the same read-only line (edit only).
3. Saving either dialog sends `keepSelling: true`; the server leaves `SalesPrice`, `MenuSectionId` and `PureVeg` as they are (new items start without them).

## Alternative flows

- **New item.** The line reads "Not on the POS yet — set a price in Sale Items after saving."

## Acceptance criteria

1. Editing a Finished recipe's name never changes its price or menu section.
2. A new Finished recipe saves with no price and no menu section.
3. The read-only line matches what Sale Items shows (one price, or the size count and range).
4. An older client that sends price and menu section without `keepSelling` still saves them (unchanged behaviour).

## Platform notes

### RMS API
`AddEditRecipeItem` + `keepSelling`; `AddEditBatchOutput` + `keepSelling`.

### Data — Tenant DB
`SP_AddEditRecipeItem`, `Sp_SaveBatchOutput` (`@KeepSelling`).

### Data — Central DB
Not touched.

### Integrations
Not touched.

### Admin dashboard
Recipe dialog, Prepared Item dialog.

## Configuration
None.

## Out of scope
- Moving POS unit, conversion or image.

## Open questions
None.

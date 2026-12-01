# 01 — Manage prepared items

## Summary

A kitchen manager keeps the items that batches produce, such as Biryani rice, Biryani chicken piece and Biryani aloo, on a new **Inventory → Prepared Items** screen. Each item has a name, unit, category and locations, but no ingredients and no price. These items are counted, transferred and wasted like any Semi-Finished item, and other recipes can use them as ingredients. They are kept off the Recipe screen so it never shows recipes with no ingredients.

## Prerequisites

- **Backend.** `GetBatchOutputList`, `GetBatchOutputDetail`, `AddEditBatchOutput`, `ChangeBatchOutputStatus` and `DeleteBatchOutput` live (see [`api-contract.md`](./api-contract.md)).
- **Data.** `StockItem.IsBatchOutput` added; `fn_IsStockItemUsed` extended (see [`data-model.md`](./data-model.md)).
- **Central.** `Meta_Menu` row `inventory.batch_output` and plan rows added (D12).
- **Depends on.** None in this feature; [02](./02-batch-recipe-outputs.md) needs these items to exist.

## Actors & preconditions

- Actor: a company user with `viewlist_batch_output` (list), `viewdetails_batch_output` (open), `create_batch_output` (add), `edit_batch_output` (edit, switch) or `delete_batch_output` (delete).
- The company has a Semi-Finished inventory type and at least one location.

## Main flow

1. The user opens **Inventory → Prepared Items**. The list shows the company's prepared items, 25 per page, with a total. Columns: Name · Unit · Category · Made by (batch recipe names, or "Not on a recipe yet") · Cost / unit (with a "Last production" or "Planned" chip, [04](./04-output-cost.md)) · Status · Actions.
2. Search (name, alias), Category, Location and Status filter on the server.
3. **＋ Add Prepared Item** opens the dialog: Name *, Unit *, Category and Locations (`SearchableMultiSelect`, every location ticked by default, optional). **Selling on the POS** (optional, D17): Menu section, Price, Veg. **More details** (collapsed) holds Alias, Alternate unit + Conversion, Sub-category, Reorder level, Shelf life (days) and Description (D15).
4. Save: the server checks permission, fields, name (unique across all of the company's items), category, any locations given, then creates a Finished `StockItem` (D17) with `IsBatchOutput = 1`, `ClassificationId = 1`, plus `ItemWarehouseMap`, a zero `Stock` row and a zero opening `StockCheck` row per location, as Raw Material does. Message: "Prepared item created".
5. Edit opens the same dialog with a read-only "Made by" line listing the batch recipes. The unit is read-only once the item is used. Save: "Prepared item updated". Removing a location leaves that location's stock rows as they are (Recipe D4).
6. The row switch turns the item off or on after a confirm: "Prepared item deactivated" / "Prepared item activated".
7. **Delete** is enabled only for an unused item. After a confirm: "Prepared item deleted" (soft delete, `IsDeleted = 1`).

## Alternative flows

- **Name taken.** "Item name already exists (Raw Material)", or the matching type, as on Raw Material.
- **Bad category / location.** "Category not found" · "One or more locations are not available".
- **Unit locked.** "The unit can't change because this item is already in use."
- **Switch off while on a recipe.** "Remove Biryani rice from Chicken Dum Biryani batch before switching it off." (D10).
- **Delete when used.** "This item is in use and can't be deleted. Deactivate it instead."
- **Stale edit.** "This item was changed by someone else. Reload and try again."
- **Not found / other company.** "Item not found".
- **No permission.** "You don't have permission to perform this action."
- **Unexpected error.** "Something went wrong. Please try again."

## Acceptance criteria

1. The Prepared Items list shows only the company's `IsBatchOutput = 1` items, never recipes or raw materials, with an exact total.
2. A new prepared item appears in Stock Check, Transfer, Wastage and Stock Report item lists like any Semi-Finished item, with zero stock at each chosen location. Saved with no location, it is added to a location's list by the first production there (D15).
3. Prepared items never appear on the Recipe list (either tab) and can't be opened in the Recipe dialog.
4. Prepared items are offered in the Recipe ingredient search (D8).
5. "Made by" lists every active batch recipe that has the item as an output.
6. Switching off an item that an active batch recipe lists is refused with the D10 message; with no such recipe it succeeds.
7. Delete is refused for an item on any active recipe output, any production output, any recipe ingredient line or with non-zero stock.
8. Another company's item id on detail, save, status or delete returns "Item not found" and changes nothing.
9. The screen meets `UI_UX_STANDARDS.md` §12 at 360–1920 px, with all feedback states ([`ui-ux.md`](./ui-ux.md)).

## Platform notes

### RMS API

`POST /Setting/GetBatchOutputList`, `GetBatchOutputDetail`, `AddEditBatchOutput`, `ChangeBatchOutputStatus`, `DeleteBatchOutput`. `[CompanyAuthorize]`; permissions per D11; company and user from the token. See [`api-contract.md`](./api-contract.md).

### Data — Tenant DB

`StockItem` (`IsBatchOutput = 1`), `ItemWarehouseMap`, `Stock`, `StockCheck`; new procedures `Sp_GetBatchOutputList`, `Sp_GetBatchOutputDetail`, `Sp_SaveBatchOutput`, `Sp_ChangeBatchOutputStatus`, `Sp_DeleteBatchOutput`. Every query filters `CompanyId` and `IsDeleted = 0`.

### Data — Central DB

New `Meta_Menu` row and `PlanMenu` rows (D12). No other change.

### Integrations

Not touched.

### Admin dashboard

Route `/admin/batch-output`. Add, edit, switch and delete are hidden without their permission. Layout in [`ui-ux.md`](./ui-ux.md).

## Configuration

Units, categories and locations come from the existing masters. The menu entry comes from the central plan.

## Out of scope

- Price, POS mapping or menu section on an output item (not sold in phase 1).
- Importing output items from Excel — TBD.

## Open questions

None.

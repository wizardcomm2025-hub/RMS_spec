# API contract — Batch Production

All `POST`, response `{ Status, Message, Data }`, company and user from the token, `[CompanyAuthorize]`. 401 for no / invalid / SuperAdmin token. Refusals: HTTP 200, `status: false`, the message from the use case.

## New endpoints

| Endpoint | Permission | Request → Data |
|---|---|---|
| `/Setting/GetBatchOutputList` | `viewlist_batch_output` | `{ pageNumber, pageSize, search, stockGroupId, locationId, isActive }` → rows `{ stockItemId, name, alias, uom, categoryName, madeBy: [name], unitCost, costSource, costDate, isActive, canDelete }` + `totalCount` |
| `/Setting/GetBatchOutputDetail` | `viewdetails_batch_output` | `{ stockItemId }` → `{ stockItemId, name, alias, uom, altUnit, conversion, stockGroupId, subStockGroupId, locationIds, reorderLevel, shelfLife, description, isActive, isUsed, madeBy, updatedAt }` |
| `/Setting/AddEditBatchOutput` | `create_batch_output` / `edit_batch_output` | the detail fields (no `stockItemId` = new) → `{ stockItemId }`; "Prepared item created" / "Prepared item updated" |
| `/Setting/ChangeBatchOutputStatus` | `edit_batch_output` | `{ stockItemId, isActive }` → "Prepared item activated" / "Prepared item deactivated" |
| `/Setting/DeleteBatchOutput` | `delete_batch_output` | `{ stockItemId }` → "Prepared item deleted" |
| `/Setting/GetBatchOutputSuggestion` | `create_recipe` or `edit_recipe` | `{ search, excludeIds }` → `{ stockItemId, name, uom, unitCost, costSource }` (top 50) |

## Changed endpoints

| Endpoint | Change |
|---|---|
| `/Setting/AddEditRecipeItem` | + `outputs: [{ stockItemId, defaultQty, costSharePct }]` (omitted / null = unchanged; `[]` = remove all). New messages in [02](./02-batch-recipe-outputs.md) |
| `/Setting/GetStockItemByIdForRecipe` | `itemDetails` + `isBatch`, `batchCost`; + `outputs: [{ recipeOutputId, stockItemId, stockItemName, uom, defaultQty, costSharePct, sortOrder, isItemActive, plannedTotal, plannedUnitCost }]` |
| `/Setting/GetRecipeListPagination` | rows + `isBatch`, `outputCount`, `batchCost`; prepared items left out |
| `/Setting/StockItemSuggestionForRecipe` | batch recipes left out; rows + `isBatchOutput`, `costSource` |
| `/Setting/GetProductionItems` | rows + `isBatch`, `outputCount` |
| `/Setting/GetProductionSheet` | + `isBatch`, `outputs` (same shape as the recipe's outputs; `defaultQty` is per recipe batch) |
| `/Setting/SaveProduction` | + `outputs: [{ stockItemId, actualQty }]` (required for a batch recipe, refused for a normal one); costs in the body ignored. Messages in [03](./03-record-batch-production.md) |
| `/Setting/GetProductionDetail` | + `isBatch`, `outputs: [{ productionOutputId, stockItemId, itemName, uom, standardQty, actualQty, costSharePct, totalCost, unitCost }]` |
| `/Setting/GetProductionList` | rows + `isBatch`, `outputCount` |
| `/Setting/AddEditProduction` | batch recipe → "Use New production to record a batch recipe." |

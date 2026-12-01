# API contract — Sale Items

All `POST`, `{ Status, Message, Data }`, company and user from the token, `[CompanyAuthorize]`. 401 for no / invalid / SuperAdmin token. Refusals: HTTP 200, `status: false`, the message from the use case.

## Endpoints

| Endpoint | Permission | Request → Data |
|---|---|---|
| `/Setting/GetSaleItemList` | `viewlist_sale_item` | `{ pageNumber, pageSize, search, menuSectionId, saleType, status ("OnPos" / "NoPrice"), kind ("Recipe" / "Batch" / "BatchOutput" / "Stock" / "SaleOnly"), export }` → rows `{ stockItemId, stockItemName, stockItemAlias, kind, canRemove, uom, menuSectionId, menuSectionName, pureVeg, sizeCount, minPrice, maxPrice, saleType, salesPrice, addOnPrice, foodCost, foodCostPct, margin, addOnFoodCostPct, onPos, updatedAt, totalCount, minAddOnPrice, maxAddOnPrice, minFoodCost, maxFoodCost, maxFoodCostPct, minMargin, maxMargin, saleTypeSummary }`. The size fields are filled only when `sizeCount = 1`; the summary fields (D36) cover all the item's servings (`saleTypeSummary` = "Menu" / "AddOn" / "Both" / "Mixed") and are null on export rows. With `export: true`, every matching size: rows `{ stockItemName, sizeName, kind, menuSectionName, pureVeg, saleType, salesPrice, addOnPrice, foodCost, foodCostPct, margin, addOnFoodCostPct, onPos }`. |
| `/Setting/GetSaleItemSizes` | `viewlist_sale_item` | `{ stockItemId }` → sizes as in the detail below, without lines (for expanding a row). |
| `/Setting/GetSaleItemDetail` | `viewlist_sale_item` | `{ stockItemId, candidate }` (`candidate: true` for a raw / Semi-Finished item being added) → `{ stockItemId, stockItemName, kind, canRemove, uom, posUom, conversion, menuSectionId, pureVeg, updatedAt, sizes: [{ sizeId (0 = default, not saved), sizeName, saleType, salesPrice, addOnPrice, posVariantId, sortOrder, foodCost, foodCostPct, margin, addOnFoodCostPct, onPos, lines: [{ stockItemId, stockItemName, qty, uom, altUom, conversion, enteredQty, enteredUom, unitCost, lineCost }] }] }`. A batch's outputs (listed first in the uses picker) come from `GetStockItemByIdForRecipe` → `outputs`. |
| `/Setting/SaveSaleItem` | `edit_sale_item` | `{ stockItemId (empty GUID `00000000-0000-0000-0000-000000000000` = create a sale-only item, Q10; `""` is rejected with 400 "could not be converted to System.Guid"), itemName (create / rename a sale-only item), menuSectionId, pureVeg, updatedAt, sizes: [{ sizeId (0 = new), sizeName, saleType, price, addOnPrice, posVariantId, lines: [{ stockItemId, qty, uom }] }] }` (order = sort order) → `{ response, stockItemId, updatedAt, extra, extra2 }`, "Sale item saved". Also adds any existing item (its `updatedAt` from `GetSaleItemCandidates`). |
| `/Setting/GetSaleItemCandidates` | `edit_sale_item` | `{ search }` → `{ stockItemId, stockItemName, kind ("Recipe" / "Batch" / "BatchOutput" / "Stock"), uom, foodCost, updatedAt }` (top 300, items not on the POS yet). |
| `/Setting/RemoveSaleItem` | `edit_sale_item` | `{ stockItemId, updatedAt }` → "Removed from the POS" (a sale-only item: "Sale item deleted"). |

## Removed

`/Setting/GetSalePortions`, `/Setting/SaveSalePortion`, `/Setting/DeleteSalePortion` (built for portions, replaced by the endpoints above).

## Changed endpoints (use case 03)

| Endpoint | Change |
|---|---|
| `/Setting/AddEditRecipeItem` | + `keepSelling` (bool, default false). The Recipe dialog sends true. |
| `/Setting/AddEditBatchOutput` | + `keepSelling` (bool, default false). The Prepared Item dialog sends true. |
| `/Setting/GetStockItemByIdForRecipe`, `/Setting/GetBatchOutputDetail` | + `saleSizeCount`, `saleMinPrice`, `saleMaxPrice`. |

## Messages

`Add at least one size` · `An item can have at most 10 sizes` · `Enter a size name` · `Use up to 50 characters` · `{size} is already a size of this item` · `Add at least one line to {size}` · `A size can have at most 20 lines` · `Enter a quantity above 0 for {item}` · `{item} is listed twice in {size}` · `One or more items are not available` · `Enter a price of 0 or more` · `Enter the add-on price for {size}` · `Choose how {size} is sold` · `Menu section not found` · `Item not found` · `Enter a name` · `Use up to 100 characters` · `{name} already exists` · `This item was changed by someone else. Reload and try again.` · `You don't have permission to perform this action.` · `Something went wrong. Please try again.` Success: `Sale item saved` · `Removed from the POS` · `Sale item deleted`.

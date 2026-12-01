# Data model — Sale Items

Tenant DB unless stated. Object files in `RMS_API/DBSCRIPT/` (UTF-16 LE, CRLF; `CREATE OR ALTER`, `IF NOT EXISTS`). **NEW** marks objects that don't exist today.

## Tables

| Table | Columns |
|---|---|
| `SaleOnlyItem` **NEW** (Q10, D30, D33) | `SaleOnlyItemId uniqueidentifier PK` (NEWID) · `CompanyId bigint` · `ItemName nvarchar(100)` · `MenuSectionId int NULL` · `PureVeg bit` · `SalesPrice decimal(10,2) NULL` (mirror, Sale Items D21) · `IsActive bit` · `IsDeleted bit` · `CreatedBy`, `CreatedAt`, `UpdatedBy`, `UpdatedAt` (UTC). Index (`CompanyId`, `IsDeleted`, `ItemName`). |
| `SaleItemSize` **NEW** (D17) | `SizeId bigint identity PK` · `CompanyId bigint` · `StockItemId uniqueidentifier FK StockItem` (the sale item) · `SizeName nvarchar(50)` · `SaleType nvarchar(10)` (Menu / AddOn / Both) · `SalesPrice decimal(10,2) NULL` · `AddOnPrice decimal(10,2) NULL` · `PosVariantId nvarchar(50) NULL` · `SortOrder int` · `IsActive bit` · `CreatedBy`, `CreatedAt`, `UpdatedBy`, `UpdatedAt` (UTC). Index (`CompanyId`, `StockItemId`, `IsActive`). Name unique per item among active rows (checked by the save). |
| `SaleItemSizeLine` **NEW** | `SizeLineId bigint identity PK` · `SizeId bigint FK SaleItemSize` · `StockItemId uniqueidentifier FK StockItem` (what is used) · `Qty decimal(18,4)` (main unit) · `EnteredQty decimal(18,4)`, `EnteredUom nvarchar(50)` (as typed) · `SortOrder int`. |

`SaleItemPortion` / `SaleItemPortionLine` are replaced by these two and their files are deleted from `DBSCRIPT/Tables/`. They were never run; if they were, the plan's re-run script drops them.

## Columns on `StockItem`

| Column | Use |
|---|---|
| `MenuSectionId`, `PureVeg` | The item's menu section and veg, edited only by `Sp_SaveSaleItem` (Q2). |
| `SalesPrice` | **Mirror** of the first active size's price (D21), for existing readers. |
| `SaleType`, `AddOnPrice` | No longer used (D1 superseded). The guarded block is removed from `StockItem.Table.sql`. If already added, the columns stay and are read once by the migration (D25). |

## Which rows are sale items (D28)

`StockItem` of the company that is active, isn't deleted, and **has at least one active `SaleItemSize`**. Its kind is one of:
- **Recipe:** Finished or Semi-Finished recipe, not a batch recipe;
- **Batch:** has an active `RecipeOutput`;
- **Prepared item:** `IsBatchOutput = 1`;
- **Stock item:** inventory type `Raw_Item`;
- **Sale-only:** a `SaleOnlyItem` row (Q10).

**Candidates** for *Sell an existing item* (D31): active `StockItem` rows of the company with `ClassificationId = 1` and no active size (Recipe, Batch, Prepared item, Stock item).

**View `vw_SellableItem` NEW (D33):** `StockItem` (`ClassificationId = 1`, `Source = 'Stock'`) UNION `SaleOnlyItem` (`Source = 'SaleOnly'`), with columns `ItemId, CompanyId, ItemName, ItemAlias, Kind (Recipe / Batch / BatchOutput / Stock / SaleOnly), IsFinished, UOM, PosUom, Conversion, MenuSectionId, PureVeg, IsActive, IsDeleted, UpdatedAt`. The sale item and add-on group procedures read item names and kinds from it. `SaleItemSize` and `AddOnGroupItem` lose their foreign key to `StockItem` (guarded drop).

## Cost (D24)

```
lineCost   = Qty × dbo.fn_GetItemUnitCost(line.StockItemId, CompanyId, 0)
foodCost   = Σ lineCost of the size
foodCostPct = foodCost / SalesPrice × 100   (NULL without price)
margin     = SalesPrice − foodCost
addOn %    = foodCost / AddOnPrice × 100
```

Default line (D19): `Qty = 1 / Conversion` for a Finished recipe with `AltUnit` and `Conversion > 0`; else `Qty = 1`; none for a Batch.

## Procedures and functions

| Object | New / changed | Change |
|---|---|---|
| `UDF/dbo.fn_SaleItems` | Rewritten; changed for Q9 | One row per sale item (D28: only items with an active size; + Kind `SaleOnly`) with `Kind` (Recipe / Batch / BatchOutput / Stock), `SizeCount`, `MinPrice`, `MaxPrice`, `OnPos`, and — when `SizeCount = 1` — that size's `SaleType`, `SalesPrice`, `AddOnPrice`, `FoodCost`, `FoodCostPct`, `Margin`, `AddOnFoodCostPct`. |
| `UDF/dbo.fn_SaleItemSizes` **NEW** | Inline TVF | Active sizes of a company with food cost, %, margin, add-on % (used by list, detail, export). |
| `SP/dbo.Sp_GetSaleItems` | Changed | Paged rows from `fn_SaleItems`. Filters: search (name, alias, size name), menu section, sold as (any size), status, kind. `@Export = 1` returns **one row per size** (D8). Paged rows add per-item summaries over its servings (D36): `MinAddOnPrice`, `MaxAddOnPrice`, `MinFoodCost`, `MaxFoodCost`, `MaxFoodCostPct`, `MinMargin`, `MaxMargin`, `SaleTypeSummary` (NULL on export rows). |
| `SP/dbo.Sp_GetSaleItemDetail` | Changed | `@Candidate bit` (1 = a raw / Semi-Finished item being added). One row per uses line, with the item fields (menu section, veg, kind, unit, POS unit, conversion, edit token) and the size fields repeated; line fields: item name, unit, alternate unit, conversion, quantities, unit cost, line cost. With no sizes it returns the default size (`SizeId` 0) and line (D19). |
| `SP/dbo.Sp_SaveSaleItem` | Rewritten; changed for Q10 | `@StockItemId`, `@MenuSectionId`, `@PureVeg`, `@UpdatedAt`, `@Sizes xml` (sizes with lines), + `@ItemName` (Q10). With `@StockItemId` NULL it creates a `SaleOnlyItem` named `@ItemName` (codes `BadItemName / ItemNameTooLong / ItemNameTaken`) and returns its id. For an existing sale-only item, `@ItemName` renames it. Lines may not use a sale-only item (`BadLine`). Applock `SaleItem_<id>`. Codes `ok / NotFound / Stale / NoSizes / TooManySizes / BadName / NameTooLong / NameTaken / BadSaleType / BadPrice / NeedAddOnPrice / BadMenuSection / NoLines / TooManyLines / BadLine / LineRepeated / BadQty`, with the size name for messages. Saves sizes (update by `SizeId`, insert new, switch off missing), replaces lines, mirrors `SalesPrice` (D21), moves `UpdatedAt`. |
| `SP/dbo.Sp_GetSaleItemCandidates` | Changed (Q9) | Every kind with no active size (D31): Recipe / Batch / BatchOutput / Stock, top 300 with search, with kind, unit, default food cost and edit token. |
| `SP/dbo.Sp_RemoveSaleItem` | Changed (D29) | Any kind: switches off all sizes and clears `SalesPrice` and `MenuSectionId`. A `SaleOnlyItem` is also deleted (`IsDeleted = 1`, `IsActive = 0`), and its add-on group links and options are switched off. Codes `ok / NotFound / Stale` (same result shape as the save: `Response, UpdatedAt, Extra, Extra2`). |
| `SP/dbo.Sp_GetSalePortions`, `Sp_SaveSalePortion`, `Sp_DeleteSalePortion` | **Deleted** | Replaced by detail / save above; the files are removed from `DBSCRIPT/SP/` and the re-run script drops them if present. |
| `SP/dbo.SP_AddEditRecipeItem` | Unchanged since use case 03 | `@KeepSelling bit = 0` (D6). |
| `SP/dbo.Sp_SaveBatchOutput` | Unchanged since use case 03 | `@KeepSelling bit = 0` (D6). |
| `SP/dbo.SP_GetStockItemByIdForRecipe`, `Sp_GetBatchOutputDetail` | Changed | Return `SaleSizeCount`, `SaleMinPrice`, `SaleMaxPrice` for the read-only "Sold at …" line (use case 03). |

## Scripts in `RMS_API/specs/sale-items/`

| File | Run on | What |
|---|---|---|
| `menu_step1_CENTRAL.sql` | Central | Unchanged (menu row, plan rows). |
| `menu_step2_TENANT.sql` | Each tenant | Unchanged (menu access, permissions). |
| `TENANT_ALL_sale_items.sql` | Each tenant (new installs) | Updated: size tables and all objects above. |
| `TENANT_sizes.sql` **NEW** | Each tenant that ran the earlier scripts | Drops portion objects if present, creates the size tables and the changed objects. |
| `TENANT_sizes_migrate.sql` **NEW** | Each tenant, after the above | Use case 06 (D25). |

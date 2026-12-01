# Data model — Batch Production

Tenant DB unless stated. Object files in `RMS_API/DBSCRIPT/` (UTF-16 LE, CRLF; `CREATE OR ALTER`, `IF NOT EXISTS`). **NEW** marks objects that don't exist today.

## Tables

| Table | Change | Columns |
|---|---|---|
| `RecipeOutput` **NEW** | New table | `RecipeOutputId` bigint identity PK · `RecipeStockItemId` uniqueidentifier FK `StockItem` (the batch recipe) · `OutputStockItemId` uniqueidentifier FK `StockItem` (a prepared item) · `DefaultQty` decimal(18,4) > 0, output main unit, per recipe batch · `CostSharePct` decimal(5,2) > 0 · `SortOrder` int · `IsActive` bit default 1 · `CompanyId` bigint · `CreatedBy`, `CreatedAt`, `UpdatedBy`, `UpdatedAt`. Index `IX_RecipeOutput_Recipe (RecipeStockItemId, IsActive)`, `IX_RecipeOutput_Output (OutputStockItemId, IsActive)` |
| `ProductionOutput` **NEW** | New table | `ProductionOutputId` bigint identity PK · `ProductionId` bigint FK `Production` · `StockItemId` uniqueidentifier FK `StockItem` · `StandardQty`, `ActualQty` decimal(18,4) · `UOM` nvarchar(50) · `CostSharePct` decimal(5,2) (recipe share) · `TotalCost`, `UnitCost` decimal(18,4) · `CompanyId` · `CreatedBy`, `CreatedAt`. Index `IX_ProductionOutput_Item (StockItemId, ProductionId)` |
| `StockItem` | **NEW** column | `IsBatchOutput` bit NOT NULL default 0 (guarded `ALTER` block appended to the table file) |
| `Production` | No schema change | For a batch recipe `ItemId` = batch recipe, `Qty` = batches; totals as today |
| `ProductionDetail`, `ReceipeDetail`, `Stock`, `StockLedger` | No schema change | Used as today |

## Rules held in the database

- A recipe is a batch recipe when it has ≥ 1 `RecipeOutput` row with `IsActive = 1`.
- Output costs in one production add up to `Production.FinalProductionCost` exactly (last output takes the remainder).
- `StockItem.YieldReport` = 100 on a batch recipe.

## Procedures and functions

| Object | New / changed | Change |
|---|---|---|
| `SP/dbo.Sp_GetBatchOutputList` | **NEW** | Paged; search, category, location, status; made by, cost, cost source, total count |
| `SP/dbo.Sp_GetBatchOutputDetail` | **NEW** | One item of the company: fields, locations, made by, used flag, edit token |
| `SP/dbo.Sp_SaveBatchOutput` | **NEW** | Add / edit with codes `ok / NameTaken / BadCategory / BadLocation / UnitLocked / Stale / NotFound` |
| `SP/dbo.Sp_ChangeBatchOutputStatus` | **NEW** | Codes `ok / NotFound / OnRecipe` (D10) |
| `SP/dbo.Sp_DeleteBatchOutput` | **NEW** | Delete if unused; codes `ok / NotFound / InUse` |
| `SP/dbo.Sp_GetBatchOutputSuggestion` | **NEW** | Active prepared items for the Outputs grid; excludes ids given |
| `SP/dbo.SP_AddEditRecipeItem` | Changed | `@Outputs` XML (null = leave as is); codes `OutputNotSemi / BadOutput / OutputRepeated / OutputIsIngredient / BadOutputQty / BadShare / ShareTotal / TooManyOutputs / BatchHasHistory / BatchUsedAsIngredient / BatchKeepOutput / BatchAsIngredient`; yield 100 and no manual cost with outputs; outputs diffed in the same transaction; prepared items refused (NotFound); outputs' stored cost refreshed |
| `SP/dbo.Sp_ChangeRecipeStatus`, `SP/dbo.Sp_DeleteRecipe` | Changed | Never act on prepared items; delete also switches off the recipe's outputs |
| `SP/dbo.SP_GetStockItemByIdForRecipe` | Changed | + `IsBatch`, `BatchCost`; refuses `IsBatchOutput` items ("Recipe not found") |
| `SP/dbo.Sp_GetRecipeOutputs` | **NEW** | Active outputs of one recipe with planned total and unit cost (recipe dialog and production sheet) |
| `SP/dbo.SP_GetRecipeListWithPagination` | Changed | Leaves out `IsBatchOutput` items; + `IsBatch`, `OutputCount`, `BatchCost` |
| `SP/dbo.Sp_GetStockItemSuggestionforRecipe` | Changed | Leaves out batch recipes; includes prepared items |
| `SP/dbo.Sp_GetProductionItems` | Changed | + `IsBatch`, `OutputCount` |
| `SP/dbo.Sp_GetProductionSheet` | Unchanged | Outputs come from `Sp_GetRecipeOutputs` |
| `SP/dbo.Sp_SaveProduction` | Changed | `@Outputs` XML; codes `OutputsChanged / BadOutputActual / NoOutput / BatchOldEndpoint`; cost split (D5); outputs into stock under the same lock and ledger context; batch item stock untouched; outputs' stored cost refreshed |
| `SP/dbo.Sp_GetProductionDetail` | Unchanged | Outputs come from `Sp_GetProductionOutputs` |
| `SP/dbo.Sp_GetProductionOutputs` | **NEW** | Outputs of one production at one of the user's locations |
| `SP/dbo.Sp_GetProductionList` | Changed | + `IsBatch`, `OutputCount` |
| `UDF/dbo.fn_GetItemUnitCost` | Changed | Branch for `IsBatchOutput = 1` (use case 04) |
| `UDF/dbo.fn_GetItemCostSource` | **NEW** | Returns `LastProduction` / `Planned` / `None` and the production date |
| `UDF/dbo.fn_IsStockItemUsed` | Changed | + active `RecipeOutput` (as output), any `ProductionOutput` |

## Central DB

`RMS_API/specs/batch-production/menu_step1_CENTRAL.sql` **NEW**: adds `Meta_Menu` `inventory.batch_output` (Recipe's parent, right after Recipe, Url `/inventory/batch_output`, HTML description) and `PlanMenu` rows for every plan that has Recipe; prints the new MenuId. Re-runnable. Since 2026-11-26 `RMS_API/specs/pos-configuration/menu_reorder_CENTRAL.sql` moves it above Recipe.

`RMS_API/specs/batch-production/menu_step2_TENANT.sql` **NEW** (each tenant DB): `CompanyMenuAccess` for companies that have Recipe, view rights for Administrator / Support roles, permission sub-module `batch_output` with the five codes (`Meta_PermissionGroup`, `Meta_Permission`) granted to Administrator / Support (`RolePermission`). Re-runnable.

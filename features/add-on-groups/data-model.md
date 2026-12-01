# Data model — Add-on Groups

Tenant DB unless stated. Object files in `RMS_API/DBSCRIPT/` (UTF-16 LE, CRLF; `CREATE OR ALTER`, `IF NOT EXISTS`). **NEW** marks objects that don't exist today.

## Tables

| Table | Columns |
|---|---|
| `AddOnGroup` **NEW** | `GroupId bigint identity PK` · `CompanyId bigint` · `GroupName nvarchar(60)` · `MinSelect int` (0–20, default 0) · `MaxSelect int NULL` (NULL = no limit) · `IsActive bit` (default 1) · `IsDeleted bit` (default 0) · `CreatedBy`, `CreatedAt`, `UpdatedBy`, `UpdatedAt` (UTC). Index (`CompanyId`, `IsDeleted`, `GroupName`). |
| `AddOnGroupOption` **NEW** | `OptionId bigint identity PK` · `GroupId bigint FK AddOnGroup` · `OptionType nvarchar(10)` ('AddOn' / 'Choice') · `SizeId bigint NULL FK SaleItemSize` (AddOn only) · `ChoiceName nvarchar(60) NULL` (Choice only) · `Price decimal(10,2) NULL` (AddOn: override, NULL = use the size's add-on price; Choice: its price, required) · `SortOrder int` · `IsActive bit`. Index (`GroupId`, `IsActive`). |
| `AddOnGroupItem` **NEW** | `GroupItemId bigint identity PK` · `GroupId bigint FK AddOnGroup` · `StockItemId uniqueidentifier FK StockItem` (the sale item) · `SortOrder int` · `IsActive bit`. Index (`StockItemId`, `IsActive`) INCLUDE (`GroupId`). |

## Rules held in the save (D2–D5)

- **Add-on option.** `SizeId` must be an active `SaleItemSize` of the company, its item active and not deleted, with `SaleType IN ('AddOn', 'Both')`.
- **Effective price.** `ISNULL(Price, SaleItemSize.AddOnPrice)`.
- **Option needs attention (D5).** An option needs attention when its size has `IsActive = 0`, has `SaleType = 'Menu'`, or belongs to an inactive or deleted item.
- **Item limit.** An item may be in at most 10 groups that are active and not deleted (`AddOnGroupItem.IsActive = 1`).

## Procedures

| Object | New / changed | Purpose |
|---|---|---|
| `UDF/dbo.fn_AddOnGroupOptions` | **NEW** | Inline function: active options of the company's groups with option name, override / add-on / effective price, food cost (`fn_SaleItemSizes`), margin and `NeedsAttention` (D5). Used by list and detail. |
| `SP/dbo.Sp_GetAddOnGroups` | **NEW** | List and filter. Filters: search (group / option / item names), status, `@StockItemId`; paging, or every row for export. Returns per group: name, rule, option count, a preview of the first 3 options with prices, item count, item names, attention count and status. With `@Export = 1` it returns one row per option (D10). |
| `SP/dbo.Sp_GetAddOnGroupDetail` | **NEW** | One group as flat rows (`RowType` 'Option' / 'Item'). Option rows carry: type, size, item and size name, choice name, override price, effective price, food cost (`fn_SaleItemSizes`), margin and the attention flag. Item rows carry: item id and name. Also returns the group's edit token. |
| `SP/dbo.Sp_GetAddOnCandidates` | **NEW** | Two sources (D11). Columns: `SizeId` (NULL for an item with no sizes), `StockItemId`, `ItemName`, `SizeName`, `Kind`, `Uom`, `AddOnPrice`, `FoodCost`. Search filters both.
<br>• `Source = 'Ready'`: sizes sold as add-ons (`AddOn` / `Both`), top 500.
<br>• `Source = 'New'`: sizes sold as *Menu* only, plus items with no active size (raw, Semi-Finished, Finished recipe, prepared item; never batch recipes), top 300. |
| `SP/dbo.Sp_SaveAddOnGroup` | **NEW** | Add or edit. Takes `@MinSelect`, `@MaxSelect`, `@Options` XML (`OptionId`, `Type`, `SizeId`, `StockItemId`, `ChoiceName`, `Price`). For a new option (D11), a Menu-only size is switched to `Both` with the price as its add-on price, and an item with no sizes gets a Regular size (`AddOn`, default line as Sale Items D19). Both set the option's override to NULL and move `StockItem.UpdatedAt`; a missing price gives code `NeedPrice`. and `@Items` XML (`<Item>guid</Item>`). Rule errors are `BadRule` (out of range) and `MinOverMax`. Uses applock `AddOnGroup_<company>` (names are unique per company). Saving keeps options by `OptionId`, inserts new ones, switches off removed ones, and replaces the item list. Codes: `ok / NotFound / Stale / BadName / NameTooLong / NameTaken / BadRule / RuleOverOptions / RequiredNeedsOptions / NoOptions / TooManyOptions / BadOption / OptionRepeated / NeedsAttention / BadChoiceName / ChoiceRepeated / BadPrice / BadItem / TooManyItems / ItemFull`, plus `Extra` (a name) for the message. |
| `SP/dbo.Sp_ChangeAddOnGroupStatus` | **NEW** | On / off, with the edit token. Switching on checks `ItemFull`. Codes `ok / NotFound / Stale / ItemFull`. |
| `SP/dbo.Sp_DeleteAddOnGroup` | **NEW** | Soft delete (D7). Codes `ok / NotFound / Stale`. |
| `SP/dbo.Sp_GetSaleItemDetail` | Changed | + `AddOnGroups nvarchar(max)` (names of the item's groups that aren't deleted, `||`-separated, inactive marked " (off)") on every row (use case 04). |

## Central DB and permissions

`RMS_API/specs/add-on-groups/menu_step1_CENTRAL.sql` **NEW**: `Meta_Menu` row `pos_configurations.add_on_group` under POS Configurations, after Sale Items, with Url `/pos_configurations/add_on_group`. It also adds `PlanMenu` rows for plans that have Sale Items.

`RMS_API/specs/add-on-groups/menu_step2_TENANT.sql` **NEW**, run on each tenant:
- `CompanyMenuAccess` and `RoleMenuPermission` for companies that have Sale Items. Menu IDs are set by hand, because central and stage are on different servers.
- The permission sub-module `add_on_group` with the four codes, granted to Administrator and Support.

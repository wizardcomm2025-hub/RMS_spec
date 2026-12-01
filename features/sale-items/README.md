# Sale Items (phase 2 of add-ons)

A **sale item** is anything the POS sells. Every sale item has **one or more sizes**. Each size has its own price and says what one sale uses from stock.

- A simple item has one size, "Regular" (Coke ₹40, Paneer Tikka ₹220).
- A dish cooked once and sold in several sizes has more. For example, Chicken Dum Biryani is sold as Full plate ₹150, Half plate ₹90 and Family pack ₹550, all from the same handi.

The list shows **only what you have chosen to sell** (Q9). One **＋ Add sale item** button either picks an existing item (a recipe, batch, prepared item, raw or Semi-Finished item) or **creates a new item or combo** made only for selling, e.g. "Special Chicken Biryani" = rice 300 g + chicken 3 + egg 1 (Q10). This feature gives all the **selling fields** one home, **POS Configuration → Sale Items**, with one list, one dialog and one Add button.

Status (2026-11-26): **Built with sizes (Q8). Change Q9 / Q10 (list starts empty; new items and combos) — approved and built 2026-11-26 (option B: own table); SQL not yet run; testing deferred.** See `RMS_API/specs/sale-items/plan.md` → "Change: add what you sell". Developer guide: [`developer-guide.html`](./developer-guide.html).

Feature code (used in test IDs): `SAL`

## Scope

- **POS Configuration → Sale Items**: every item you sell, with its sizes, price range, food cost, food-cost % and margin; filters; CSV export (one row per size).
- **One dialog** per sale item: menu section, veg, and a **Sizes** list (name, sold as, price, add-on price, PosPro variant, what it uses). A one-size item looks like a plain price form; **＋ Add size** turns it into Full / Half / Family.
- **＋ Add sale item**: *Sell an existing item* (search every recipe, batch, prepared item, raw and Semi-Finished item not on the POS yet) or *Create a new item / combo* (name it, then say what one serving uses). **Remove from POS** for every kind.
- Price, menu section and veg **move off** the Recipe and Prepared Item dialogs; those dialogs show a read-only "Sold at …" line with a link.
- A one-time script moves today's prices into a "Regular" size (use case 06).

## Out of scope

- Add-on groups, attaching extras to plates, POS catalogue (phase 3).
- Stock deduction on bills (phase 4 uses each size's "uses" lines).
- Creating inventory items here. New items made here are sale-only: they have no stock, are never produced, and never appear in inventory screens (Q10).
- PosPro item mapping: unchanged.
- POS unit, conversion and image: stay on the Recipe.

## Use cases

| # | File | Use case |
|---|---|---|
| 01 | [`01-view-sale-items.md`](./01-view-sale-items.md) | See every sale item with its sizes, prices, food cost and margin; filter; export CSV |
| 02 | [`02-edit-selling-fields.md`](./02-edit-selling-fields.md) | Set an item's price and sizes in one dialog |
| 03 | [`03-selling-fields-moved.md`](./03-selling-fields-moved.md) | Recipe and Prepared Item dialogs no longer edit selling fields; they show where the item sells |
| 04 | [`04-add-raw-or-semi-finished.md`](./04-add-raw-or-semi-finished.md) | Add an existing item to the POS (any kind), or remove it |
| 05 | [`05-sizes.md`](./05-sizes.md) | Sell one cooked batch in several sizes from the same production |
| 06 | [`06-move-prices-to-sizes.md`](./06-move-prices-to-sizes.md) | One-time move of existing prices into a "Regular" size |
| 07 | [`07-new-sale-item.md`](./07-new-sale-item.md) | Create a new sale item or combo made only for selling |

## Key concepts

| Term | Meaning |
|---|---|
| **Sale item** | An item with at least one active size: an existing recipe, batch, prepared item or stock item that was added, or a sale-only item (D28). |
| **Sale-only item** | An item created in Sale Items just for selling (a dish name or a combo). It has no stock and no recipe of its own; its sizes say what one serving uses from other items (Q10). |
| **Size** | One way of selling a sale item. It has its own name, price, add-on price, sold as and PosPro variant, plus **uses** lines. It is called "Regular" when the item has only one. |
| **Uses** | What one sale of a size takes from stock, e.g. Half plate = Biryani rice 150 g + chicken 1 + aloo 1. Food cost and (in phase 4) stock deduction come from these lines. |
| **Batch** | A batch recipe (one handi → rice, chicken, aloo). It is cooked in Production and sold through sizes that use its outputs. |
| **Sold as** | Per size: Menu (on its own), Add-on (only as an extra), Both. |
| **Add-on price** | Per size: price when sold as an extra, e.g. chicken piece ₹70 alone, ₹60 as an add-on. |
| **Food cost** | Cost of one sale of a size: Σ uses qty × item unit cost (D24). |
| **On POS** | At least one size has a price (or, for Add-on, an add-on price). Otherwise "No price yet". |

## Decisions

| # | Decision | Date |
|---|---|---|
| Q1 | **Reuse existing items** (recipes, prepared items, stock items) as sale items; no new item master. | 2026-11-25 |
| Q2 | Selling fields have one home: **POS Configuration → Sale Items**. POS unit, conversion and image stay on the Recipe. | 2026-11-25 |
| Q3 | Recipe and Prepared Item dialogs show a **read-only line + link**. A new Finished recipe no longer needs a price or menu section to be saved. | 2026-11-25 |
| Q4 | Finished recipes, batches and prepared items are **always listed**, with On POS / No price yet. | 2026-11-25 |
| Q5 | Food cost, food-cost % and margin are **columns on Sale Items**, with **Export CSV**. | 2026-11-25 |
| Q6 | **Raw and Semi-Finished items can be sale items**, added with **＋ Add item to POS** and taken off with **Remove from POS**. | 2026-11-25 |
| Q7 | Plate sizes are **sizes of one item, not separate recipes**: the kitchen cooks once, every size sells from that production. | 2026-11-25 |
| Q8 | **Every sale item has one or more sizes** (2026-11-25). One kind of row, one dialog, one "Add to POS" list; the word on screen is **Size**. Replaces the earlier split between one-price items and "dishes with portions". | 2026-11-25 |
| Q9 | **The list starts empty** (2026-11-26). An item is on Sale Items only once it has been added (it has an active size). Creating a recipe or prepared item no longer lists it. One **＋ Add sale item** button covers every kind. Replaces Q4. | 2026-11-26 |
| Q10 | **New items and combos are created in Sale Items** (2026-11-26). *Create a new item / combo* asks for a name, then the usual dialog (menu section, veg, sizes and what one serving uses, from any item). Stored in its **own table `SaleOnlyItem`** (option B, 2026-11-26), never in `StockItem`, so inventory screens can't show it. | 2026-11-26 |
| D2 | Price ≥ 0 and ≤ 99,999,999.99, 2 decimals, optional. Sold as Add-on or Both needs an add-on price (0 allowed, e.g. a free spice choice). The price field is hidden for Add-on. | 2026-11-25 (default) |
| D5 | Saving a sale item uses the item's edit token (`StockItem.UpdatedAt`) and moves it; a Recipe dialog left open across a Sale Items save reports "changed by someone else". | 2026-11-25 (default) |
| D6 | Recipe and Prepared Item saves send `KeepSelling = true`: price, menu section and veg are left as they are. Old callers keep today's behaviour. | 2026-11-25 (default) |
| D7 | Permissions `viewlist_sale_item` (screen), `edit_sale_item` (save, add, remove). Menu **POS Configuration → Sale Items** (`pos_configurations.sale_item`, Url `/pos_configurations/sale_item` → `/admin/sale-item`). | 2026-11-25 (default) |
| D8 | CSV export = every size of every row matching the filters (no paging), one line per size, amounts with 2 decimals. A size line reads "Chicken Dum Biryani batch — Half plate"; a one-size item is just its name. File `sale-items-YYYY-MM-DD.csv`. | 2026-11-25 (default) |
| D10 | Raw Material keeps no price field; a price set here survives a Raw Material save. | 2026-11-25 (default) |
| D17 | Tables **`SaleItemSize`** and **`SaleItemSizeLine`** (renamed from `SaleItemPortion` / `SaleItemPortionLine`, which were never run). Sizes hold name, sold as, price, add-on price, PosPro variant, sort order and active. **Menu section and veg stay on the item** (`StockItem.MenuSectionId`, `PureVeg`), one per item. | 2026-11-25 (default) |
| D18 | **Listed automatically:** active Finished recipes, batch recipes ("Batch") and prepared items of the company. **Listed after ＋ Add item to POS:** active raw and Semi-Finished items (not batch recipes); they stay on the list while they have at least one active size. Inactive and deleted items are never listed. | 2026-11-25 (default) |
| D19 | **Default size** for an item with no sizes: name "Regular", sold as Menu, no price, and one uses line = the item itself. For a Finished recipe that is 1 POS unit (1 ÷ conversion of the main unit when a POS unit is set); for anything else, 1 main unit. A Batch has no default line (pick its outputs). | 2026-11-25 (default) |
| D20 | Limits: size name 1–50 characters, unique within the item; up to **10 sizes** per item and **20 uses lines** per size. A uses line can be any active item of the company **except a batch recipe** (its outputs stand in). Quantity > 0, entered in the item's main or alternate unit and stored in the main unit. An item appears at most once per size. | 2026-11-25 (default) |
| D21 | **Price mirror:** after each save the first active size's price (lowest sort order) is copied to `StockItem.SalesPrice`, so today's readers (POS item mapping, reports, PosPro sync) keep a price. No active sizes → NULL. | 2026-11-25 (default) |
| D22 | **One save per item:** `SaveSaleItem` takes the menu section, veg and the full list of sizes with their lines. Sizes left out are switched off (`IsActive = 0`, kept for later bills); lines of a saved size are replaced. | 2026-11-25 (default) |
| D23 | **Remove from POS** is for raw and Semi-Finished items only: it switches off all their sizes and clears `SalesPrice` and `MenuSectionId`. The item leaves the list and is untouched in Raw Material / Recipe. A Finished recipe, Batch or prepared item can't be removed; leaving it with no sizes shows "No price yet". | 2026-11-25 (default) |
| D24 | Size food cost = Σ (line `Qty` × `fn_GetItemUnitCost(item)`); food-cost % = food cost ÷ price × 100 (blank without price); margin = price − food cost; add-on % uses the add-on price. A one-size row shows that size's figures; a row with several sizes shows the price range and "{n} sizes", and the figures appear on the expanded size rows. | 2026-11-25 (default) |
| D25 | **Move existing prices** (use case 06): a re-runnable tenant script gives every sale item that has `SalesPrice` set and no sizes a "Regular" size. The size gets that price (plus `AddOnPrice` / `SaleType` when those columns exist) and the default line (D19). Items that already have sizes are skipped. | 2026-11-25 (default) |
| D27 | **The dialog is a sizes table** (2026-11-25, user feedback): one row per size with Size, Price, One serving uses, Food cost, Food %, Margin. Each row has a **Sold as** dropdown — Menu item, Add-on only, Menu + add-on — that shows only the price fields that apply; the Add-on price column appears when any size uses it. PosPro variant is not shown (kept as stored, phase 3). With one size the name may stay blank (saved as "Regular"). | 2026-11-25 |
| D28 | **Listed = has at least one active size**, for every kind: Recipe, Batch, Prepared item, Stock item, Sale-only. Inactive or deleted items are never listed. Replaces D18. | 2026-11-26 (default) |
| D29 | **Remove from POS** works for every kind. It switches off the item's sizes and clears `SalesPrice` and `MenuSectionId`. An inventory item stays untouched in Inventory and can be added again. A sale-only item is deleted (`IsDeleted = 1`), because it exists only for selling. Its confirm reads "Delete {name}? It is removed from the POS and its add-on groups. This can't be undone." Replaces D23. | 2026-11-26 (default) |
| D30 | **Sale-only item fields.** Name 1–100 characters, unique among the company's items that aren't deleted ("{name} already exists"). Kind caption "Sale-only" (code `SaleOnly`). Its name is editable in the Sale Items dialog (only for sale-only items). It needs at least one uses line per size, like any item; a combo can use another Finished recipe, prepared item, raw or Semi-Finished item, but never a batch recipe or another sale-only item. | 2026-11-26 (default) |
| D31 | **Candidates for *Sell an existing item*:** active items of the company that have no active size: Finished, Semi-Finished and batch recipes, prepared items and raw materials (not sale-only items). The picker is grouped Recipe / Batch / Prepared item / Stock item. | 2026-11-26 (default) |
| D32 | **Shortcut from inventory.** The Recipe and Prepared Item dialogs' "Not on the POS yet" line links to `/pos_configurations/sale_item?add={stockItemId}`, which opens Add sale item with that item already picked. | 2026-11-26 (default) |
| D33 | **One item key, two sources.** `SaleItemSize.StockItemId` and `AddOnGroupItem.StockItemId` hold either a `StockItem` id or a `SaleOnlyItem` id (GUIDs don't clash); their foreign keys to `StockItem` are dropped and the save procedures check the id instead. View **`vw_SellableItem`** lists both sources (name, kind, unit, menu section, veg, active / deleted, edit token) for the sale item and add-on group procedures. Inventory procedures are untouched; a sale-only item can't be an ingredient, a uses line, a PO line, a requisition / transfer / wastage / stock-check item. | 2026-11-26 |
| D26 | Kind is a small caption, not a behaviour: **Recipe** (Finished or Semi-Finished recipe), **Batch**, **Prepared item**, **Stock item** (raw), **Sale-only** (Q10). The Kind filter uses the same five words. | 2026-11-25 (default) |
| D34 | **"Serving", never blank** (2026-11-26, user feedback). On screen a size is a **serving**: the column, field and buttons read "Serving", "Servings and prices", "＋ Add serving", "Remove serving", and messages say "serving" ("Name each serving", "Half is already a serving of this item", "An item can have at most 10 servings"). The name is always shown and required: the first row starts as **Regular** (no longer shown blank). **＋ Add serving** fills a name: when the only row is still "Regular" it becomes "Full" and the new row is "Half"; otherwise the new row is "Serving N" (the next free number), selected so typing replaces it. While a serving name is focused, quick-pick chips *Regular · Half · Full · Small · Medium · Large* fill it in one click. Tables, columns, procedures, the API and code names keep `Size` (`SaleItemSize`, `SizeName`). | 2026-11-26 |
| D35 | **Uses picker and panel** (2026-11-26, user feedback). The item picker groups items as *From this batch* → *Prepared items* (with the batch recipe that makes each, from Prepared Items) → one group per inventory type (Semi-Finished, Raw Material, Finished…), headings with counts, captions with cost per unit. The uses panel is a labelled grid (Item · Quantity · Cost) with the serving's food cost, and the panel starts closed; opening it shows one empty line ready to fill. UI only; no API or DB change. See `ui-ux.md` §2. | 2026-11-26 |
| D36 | **List rows with several servings** (2026-11-26, user feedback). No arrow before the name: every item name starts at the same edge. The caption's "· {n} servings ▾" is the expand button (`aria-expanded`, "Show servings of {name}" / "Hide servings of {name}"; ▴ when open). The row shows summaries instead of "—": **Sold as** one chip when every serving has the same type, otherwise "Mixed"; **Price**, **Add-on**, **Food cost** and **Margin** as min – max ranges (one value when equal; "—" when no serving has one); **Food %** the highest serving's (colour rules as usual, tooltip "Highest of {n} servings"). Opened servings are indented under the name with a left accent border. `Sp_GetSaleItems` returns `MinAddOnPrice`, `MaxAddOnPrice`, `MinFoodCost`, `MaxFoodCost`, `MaxFoodCostPct`, `MinMargin`, `MaxMargin`, `SaleTypeSummary` on paged rows (NULL on export rows). | 2026-11-26 |

### Superseded

| # | Was | Replaced by |
|---|---|---|
| D1 | `StockItem.SaleType`, `StockItem.AddOnPrice` columns | Per size (D17). If the columns were already added they stay unused; D25 reads them once. |
| D3, D14 | Food cost from the item cost ÷ conversion; portion cost from lines | D24 (every size uses lines) |
| D4 | Batch recipes are not sale items | D18 (a Batch is listed and sold through sizes) |
| Q4, D18 | Finished recipes, batches and prepared items always listed | Q9, D28 (listed once added) |
| D23 | Remove from POS for raw and Semi-Finished only | D29 (every kind) |
| D9 | Raw / Semi-Finished listed when `SaleType` is set | D18 (listed while they have an active size), D23 |
| D11–D16 | Dishes and portions as a separate kind | Q8, D17–D22 |

## Data and API

- Data model: [`data-model.md`](./data-model.md)
- API contract: [`api-contract.md`](./api-contract.md)
- UI / UX: [`ui-ux.md`](./ui-ux.md)
- Test cases: [`test-cases/README.md`](./test-cases/README.md)
- Plan, tasks, results: `RMS_API/specs/sale-items/`
- Module explainer: `RMS_API/specs/MODULES.md`

## Depends on

Recipe (Finished and Semi-Finished recipes, cost, POS unit), Batch Production (batch recipes, outputs, D17 Finished type), Raw Material, Menu Section, POS item mapping (unchanged), central menu and permissions.

## Cross-cutting open questions

None.

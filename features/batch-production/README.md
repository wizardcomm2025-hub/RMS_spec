# Batch Production (multi-output)

One cooking can make **several stock items**. A dum biryani handi gives biryani rice, chicken pieces and aloo. This feature lets the kitchen:

- define those output items on a new **Inventory → Prepared Items** screen;
- list them on a **batch recipe** with a default quantity and a cost share;
- record a **batch production** that takes the ingredients once and adds every output to stock, splitting the batch cost between them.

This is phase 1 of the Toppings & Add-ons proposal ([Biryani Add-ons — Detailed Proposal](https://claude.ai/artifact/GFQTkCmFx3hRoJib8nfe2c)). Sale items, add-on groups and stock deduction on bills are later phases and are not in this spec.

Status (2026-11-24): **Built — approved 2026-11-24; SQL not yet run; testing deferred.** Plan: [`RMS_API/specs/batch-production/plan.md`](../../../RMS_API/specs/batch-production/plan.md). Developer guide: [`developer-guide.html`](./developer-guide.html).

Feature code (used in test IDs): `BAT`

## Scope

- New screen **Inventory → Prepared Items**: list, add / edit, switch on / off, delete if unused.
- Recipe: a new **Outputs** grid that turns a Semi-Finished recipe into a batch recipe.
- Production: an **Outputs** table for batch recipes, with actual quantities, a cost split and unit costs.
- Output item cost: the last production's unit cost, otherwise the planned cost.

## Out of scope

- Sale items, add-on groups, POS catalogue and stock deduction on bills (proposal phases 2–5).
- Other item pickers (Requisition, Transfer, Wastage, Stock Check): a batch recipe can still appear there with zero stock. A later change can hide it.
- Editing or cancelling a production (unchanged: Production Q4).
- Converting a recipe that already has stock or productions into a batch recipe (refused, D9).
- Moving existing data: no current recipe becomes a batch recipe automatically.

## Use cases

| # | File | Use case |
|---|---|---|
| 01 | [`01-batch-output-items.md`](./01-batch-output-items.md) | Manage prepared items on the Prepared Items screen |
| 02 | [`02-batch-recipe-outputs.md`](./02-batch-recipe-outputs.md) | Give a recipe its outputs, default quantities and cost shares |
| 03 | [`03-record-batch-production.md`](./03-record-batch-production.md) | Record a batch production: actual outputs, cost split, stock |
| 04 | [`04-output-cost.md`](./04-output-cost.md) | Cost of an output item for stock value and other recipes |

## Key concepts

| Term | Meaning |
|---|---|
| **Prepared item** | A Finished `StockItem` with `IsBatchOutput = 1` (D17). It has no ingredients and is only made by batch recipes. Example: Biryani rice (kg). |
| **Batch recipe** | A Semi-Finished recipe with at least one active `RecipeOutput` row. It is never stocked, never an ingredient and never on the POS. Example: Chicken Dum Biryani batch. |
| **Output** | One row of a batch recipe: output item, default quantity per batch, cost share %. |
| **Cost share** | The part of a batch's final cost that one output carries. The shares on a recipe total 100%. |
| **Planned cost** | Today's batch cost × share ÷ default quantity. Used before an output has ever been produced. |

## Decisions

| # | Decision | Date |
|---|---|---|
| Q1 | Build **phase 1 only**: multi-output production. No PosPro change. | 2026-11-24 |
| Q2 | **Fixed cost share per output**, set on the recipe, totalling 100%. Production splits the actual final cost by those shares. | 2026-11-24 |
| Q3 | Output quantities are **editable on Production**. The screen warns when one differs from its standard by more than 10%; it never blocks. | 2026-11-24 |
| Q4 | Output item cost = **unit cost of its latest production**, else the **planned cost**. | 2026-11-24 |
| Q5 | A batch recipe is **never an ingredient, never stocked, never on the POS**. | 2026-11-24 |
| Q6 | Output items live on a **separate Prepared Items screen**. The batch recipe stays on the Recipe screen. | 2026-11-24 |
| D1 | *(Type replaced by D17: prepared items are Finished.)* A prepared item uses the company's Semi-Finished inventory type and `ClassificationId = 1`, like a recipe. Its name is unique across all of the company's items. Its unit is locked once used (Recipe Q5). | 2026-11-24 (default) |
| D2 | Only a **Semi-Finished** recipe can have outputs; at most **20** outputs. A recipe with outputs is a batch recipe and shows a "Batch" chip in the Recipe list. | 2026-11-24 (default) |
| D3 | Each output: an active prepared item of the company, listed once, default quantity > 0 in the item's main unit (per recipe batch), share > 0 with up to 2 decimals. Shares total exactly 100.00. | 2026-11-24 (default) |
| D4 | On a batch recipe, yield is fixed at 100% (the outputs carry the yield). Production quantity is the number of batches in the recipe unit. Standard ingredient = line × quantity ÷ batch qty; standard output = default qty × quantity ÷ batch qty. | 2026-11-24 (default) |
| D5 | Cost split: output cost = final cost × share. An output entered as 0 gets no cost; its share is spread over the other outputs in proportion to their shares. At least one output must be above 0. The last output takes the rounding remainder, so the outputs add up to the final cost exactly. Unit cost = output cost ÷ actual qty. | 2026-11-24 (default) |
| D6 | Stock: ingredients go down as today; each output with qty > 0 goes up at the location (row created in the main unit when missing). The batch recipe's own stock is never touched. Ledger move type "Production", ref "Production #id", as today. | 2026-11-24 (default) |
| D7 | Planned cost when an item is output of several batch recipes: the first active one by name. | 2026-11-24 (default) |
| D8 | A batch recipe is refused as an ingredient on save and left out of the ingredient search. Prepared items **are** offered as ingredients. | 2026-11-24 (default) |
| D9 | Adding outputs to a recipe that has non-zero stock or any production is refused. Removing the last output from a batch recipe that has productions is refused. | 2026-11-24 (default) |
| D10 | A prepared item can't be switched off while an active batch recipe lists it. "Used" (delete, unit lock) also counts active `RecipeOutput` rows and any `ProductionOutput` row. | 2026-11-24 (default) |
| D11 | Permissions: `viewlist_batch_output`, `viewdetails_batch_output`, `create_batch_output`, `edit_batch_output`, `delete_batch_output`. The Outputs grid uses the Recipe permissions; batch production uses the Production permissions. | 2026-11-24 (default) |
| D12 | Menu: **Inventory → Prepared Items** (`inventory.batch_output`, menu Url `/inventory/batch_output` rewritten to `/admin/batch-output` like Recipe), right **above** Recipe (moved 2026-11-26 by `RMS_API/specs/pos-configuration/menu_reorder_CENTRAL.sql`; first added after it). Added to every plan that has Recipe; existing restaurants with Recipe get it, and the five permission codes, from the tenant step. | 2026-11-24 (default) |
| D14 | A recipe that is already an ingredient of another recipe can't get outputs: "This recipe is an ingredient of {name}. Remove it there before adding outputs." (found while building; same reason as Q5). | 2026-11-24 (default) |
| D15 | Simpler Prepared Item dialog: only **Name** and **Unit** are required. Locations are optional (all ticked by default when adding). Saving a production adds the output item to that location's item list when it isn't there yet, so it shows in Stock Check, Transfer and Wastage wherever it is made. Alias, alternate unit, sub-category, reorder level, shelf life and description sit under a collapsed **More details**. | 2026-11-25 |
| D16 | **Semi-Finished and Finished recipes** can both have outputs (replaces the Semi-Finished-only part of D2). A Finished batch recipe is still never stocked itself; only its outputs go into stock. | 2026-11-25 |
| D17 | Prepared items are **Finished** items (replaces the Semi-Finished part of D1; confirmed again 2026-11-26), so they can be sold on the POS alone or as add-ons. The dialog has an optional **Selling on the POS** part: menu section, price, veg. They stay usable as recipe ingredients (the Finished-ingredient rule skips them). Saving an older Semi-Finished prepared item moves it to Finished; `TENANT_rerun_2026-11-25.sql` moves the existing ones. | 2026-11-25 |
| D18 | Price, menu section and veg of prepared items moved to **POS Configuration → Sale Items** (Sale Items Q2); the Prepared Item dialog shows them read-only with a link. | 2026-11-25 |
| D19 | **On-screen name "Prepared item"** (2026-11-26, user feedback): what was shown as "Batch output" is now "Prepared item" everywhere on screen (Inventory → Prepared Items, the recipe's Prepared items section, Production, Sale Items, Add-on Groups, API messages, menu and permission names). URLs, permission codes, tables, columns, procedures and code names keep `batch_output` / `BatchOutput`. Rename scripts: `specs/batch-production/rename_prepared_items_CENTRAL.sql`, `rename_prepared_items_TENANT.sql`. | 2026-11-26 |
| D13 | Times follow the screens they extend: Production and stock rows keep local server time, as today. The UTC rule (Stock Check pilot) is not applied here. | 2026-11-24 (default) |

## Data and API

- Data model: [`data-model.md`](./data-model.md)
- API contract: [`api-contract.md`](./api-contract.md)
- UI / UX: [`ui-ux.md`](./ui-ux.md)
- Test cases: [`test-cases/README.md`](./test-cases/README.md)
- Implementation plan, tasks and test results: `RMS_API/specs/batch-production/`
- Module explainer: `RMS_API/specs/MODULES.md`

## Depends on

Recipe (ingredients, cost function, dialog), Production (sheet, save, view), Raw Material (units, used check), Setting → Location, Category Master, central menu and plans.

## Cross-cutting open questions

None.

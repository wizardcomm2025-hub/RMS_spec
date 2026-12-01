# 04 — Cost of an output item

## Summary

A prepared item has no ingredients, so it can't use the recipe cost formula. Its cost is the **unit cost of its latest production**. Before it has ever been produced, the **planned cost** is used instead: today's batch cost × share ÷ default quantity. This cost feeds every place that already uses `fn_GetItemUnitCost`: recipe cost when the item is an ingredient, production ingredient cost, and the stock reports.

## Prerequisites

- **Data.** `fn_GetItemUnitCost` extended; `ProductionOutput` and `RecipeOutput` exist (see [`data-model.md`](./data-model.md)).
- **Depends on.** [02](./02-batch-recipe-outputs.md) for the planned cost and [03](./03-record-batch-production.md) for the production cost.

## Actors & preconditions

System behaviour; no user action. Any screen that shows an item cost.

## Main flow

1. For a prepared item, the cost function looks for the latest active `ProductionOutput` row of the item in the company with quantity > 0, ordered by production date, then production id, newest first. If found, its `UnitCost` is the cost.
2. Otherwise it takes the first active batch recipe (by name) that lists the item (D7). Planned cost = batch cost of that recipe for one batch × share ÷ 100 ÷ default qty. Batch cost = Σ (ingredient line `PrimaryQty` × ingredient cost), as Recipe use case 03 already works it out.
3. If neither exists, the cost is 0 and screens show "No cost", as for any item without a cost.
4. For a **batch recipe** item, the function returns its batch cost per recipe unit (unchanged formula, yield fixed at 100). This is shown on the Recipe screen only; the recipe is never an ingredient or stocked.
5. Prepared Items list, Recipe Outputs grid and the Recipe ingredient line show the cost with a chip: **Last production** (with the date) or **Planned**.

## Alternative flows

- **Output whose latest production had 0 quantity.** Skipped; the next older production with a quantity counts.
- **Batch recipe switched off.** Planned cost uses the next active batch recipe; with none left and no production, the cost is 0.

## Acceptance criteria

1. Before any production, Biryani rice costs ₹61.60 / kg (₹1,540 × 40% ÷ 10) and shows "Planned".
2. After a production with actual 44 chicken pieces, Biryani chicken piece costs ₹17.50 / pc and shows "Last production 24 Nov 2026".
3. A recipe that uses 0.3 kg Biryani rice as an ingredient shows a line cost of ₹18.48 before production and follows the production cost afterwards.
4. A later production on an earlier date doesn't replace the cost of a production on a later date.
5. Raw materials and normal recipes cost exactly what they cost before this change.

## Platform notes

### RMS API

No new endpoint. Existing responses that carry `unitCost` return the new value; Prepared Items and Recipe responses add `costSource` (`LastProduction` / `Planned` / `None`) and `costDate`.

### Data — Tenant DB

`UDF/dbo.fn_GetItemUnitCost` (new branch for `IsBatchOutput = 1`), new `UDF/dbo.fn_GetItemCostSource` (source + date for display).

### Data — Central DB

Not touched.

### Integrations

Not touched.

### Admin dashboard

Cost chips on Prepared Items list and Recipe Outputs / ingredient lines ([`ui-ux.md`](./ui-ux.md)).

## Configuration

None.

## Out of scope

- Weighted average or FIFO valuation of output stock — TBD.
- Storing a cost history per output item beyond `ProductionOutput`.

## Open questions

None.

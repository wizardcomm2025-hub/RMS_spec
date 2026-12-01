# 03 — Record a batch production

## Summary

When the cook makes a batch recipe, **Production → New** shows the ingredients as today and a new **Outputs** table. Outputs are prefilled with the standard quantities, and the cook enters what actually came out. On save, ingredients leave stock once, every output with a quantity enters stock, and the final cost is split by the recipe's shares into a unit cost per output.

## Prerequisites

- **Backend.** `GetProductionItems`, `GetProductionSheet`, `SaveProduction`, `GetProductionDetail` and `GetProductionList` extended (see [`api-contract.md`](./api-contract.md)).
- **Data.** `ProductionOutput` table; `Sp_SaveProduction` and the production read procedures changed (see [`data-model.md`](./data-model.md)).
- **Depends on.** [02](./02-batch-recipe-outputs.md) — a batch recipe must exist. Serial after 02 for end-to-end tests; the API can be built in parallel.

## Actors & preconditions

- Actor: a company user with `create_product` (record), `viewlist_product` (list), `viewdetails_product` (view).
- The batch recipe is active, has ingredients and at least one active output, and the user is mapped to the location.

## Main flow

1. **New production**: the item picker lists batch recipes with a "Batch" chip. Picking one sets the Quantity label to "Batches" and the hint to "1 batch = 1 Nos" (the recipe batch and unit).
2. Picking item + location loads the ingredients as today (standard = line × quantity ÷ batch, D4), plus the **Outputs** table: Output · Unit · Standard (default qty × quantity ÷ batch) · **Actual** (prefilled with Standard, editable) · Variance · Share % · Cost ₹ (preview) · ₹ / unit (preview).
3. When an Actual differs from its Standard by more than 10%, the row shows a warning colour and "40 pcs is 11% below the standard 45 pcs". Saving is still allowed (Q3).
4. The sticky footer shows Ingredients ₹ · Adjustments ₹ · Overhead ₹ · **Final ₹** and "3 outputs" instead of one unit cost.
5. Confirm: "Record 1 batch of Chicken Dum Biryani batch at Central Kitchen? Ingredients go out of stock and 3 outputs go into stock now. The production can't be changed later."
6. The server checks everything Production already checks, plus: every active output of the recipe is sent exactly once and nothing else, each Actual ≥ 0, at least one Actual > 0. Then, in the same transaction and stock lock:
    1. saves the header and ingredient lines as today;
    2. splits the final cost by share (D5) and saves one `ProductionOutput` row per output (qty, share, total cost, unit cost);
    3. takes the ingredients out of stock;
    4. adds each output with Actual > 0 at the location (row created when missing) and, when the output isn't on that location's item list yet, adds it there (D15). The batch recipe's own stock is never touched (D6).
7. Message: "Production of 1 batch Chicken Dum Biryani batch saved". The view page opens.
8. **View** shows a read-only Outputs table: Output · Standard · Actual · Variance · Share % · Cost ₹ · ₹ / unit. The PDF prints it too.
9. **List** shows batch rows as "Chicken Dum Biryani batch · 3 outputs", with "—" in the Unit ₹ column.

## Worked example

Batch recipe: chicken 5 kg at ₹220 + basmati 4 kg at ₹110 per batch (batch 1 Nos). Outputs: rice 10 kg 40%, chicken piece 45 pcs 50%, aloo 30 pcs 10%. Production: 1 batch, no overhead → final ₹1,540.00.

| Actuals entered | Rice | Chicken piece | Aloo |
|---|---|---|---|
| 10 kg / 45 / 30 | ₹616.00 → ₹61.60 / kg | ₹770.00 → ₹17.11 / pc | ₹154.00 → ₹5.13 / pc |
| 10 kg / 44 / 30 | ₹616.00 → ₹61.60 / kg | ₹770.00 → ₹17.50 / pc | ₹154.00 → ₹5.13 / pc |
| 10 kg / 45 / 0 | ₹684.44 → ₹68.44 / kg | ₹855.56 → ₹19.01 / pc | ₹0.00, no stock added |

## Alternative flows

- **Outputs changed since loading.** "Recipe outputs have changed. Reload the production sheet." (missing, extra or repeated output).
- **Negative actual.** "Actual quantity can't be negative for Biryani aloo".
- **All zero.** "Enter at least one output quantity".
- **No active outputs left.** "Select an item that has a recipe" (recipe switched to normal or off).
- Every existing Production message still applies (short stock, location, date, overhead, adjustment reason, permission).

## Acceptance criteria

1. The first row of the worked example saves three `ProductionOutput` rows whose total costs add up to exactly ₹1,540.00, and stock rises by 10 kg, 45 and 30 at the location.
2. The third row gives aloo no cost and no stock movement; the other two outputs carry the whole ₹1,540.00.
3. The batch recipe's own stock row stays at 0 after any number of productions.
4. Ingredients leave stock exactly as in a normal production (short stock still blocks, lock still held).
5. A missing, extra or repeated output in the request is refused with the outputs-changed message; nothing is saved.
6. Over-posted costs or unit costs in the request are ignored; the server's split is saved.
7. A normal (non-batch) production saves and shows exactly as before. No `ProductionOutput` rows are written for it.
8. The old `AddEditProduction` endpoint refuses a batch recipe: "Use New production to record a batch recipe."
9. The 10% warning shows at 11% and not at 10%.
10. View, list and PDF show the outputs as described; at 360 px the Outputs table scrolls sideways with the output name pinned.

## Platform notes

### RMS API

`POST /Setting/GetProductionItems` (+ `isBatch`, `outputCount`), `GetProductionSheet` (+ `outputs`), `SaveProduction` (+ `outputs`), `GetProductionDetail` (+ `outputs`), `GetProductionList` (+ `isBatch`, `outputCount`); `AddEditProduction` refuses batch recipes. Permissions unchanged. See [`api-contract.md`](./api-contract.md).

### Data — Tenant DB

`ProductionOutput` written; `Stock` and the ledger trigger as today; `Production.Qty` = batches. Procedures in [`data-model.md`](./data-model.md).

### Data — Central DB

Not touched.

### Integrations

Not touched. The production of an output item doesn't reach PosPro.

### Admin dashboard

`/admin/production/add`, `/admin/production/view`, `/admin/production`. Layout in [`ui-ux.md`](./ui-ux.md).

## Configuration

None.

## Out of scope

- Per-production change of shares (shares come from the recipe only).
- Editing or cancelling a saved production.

## Open questions

None.

# 02 — Give a recipe its outputs

## Summary

On the Recipe dialog, a Semi-Finished or Finished recipe gets a new **Outputs** grid (D16). Each row names a prepared item, its default quantity per batch and its cost share. A recipe with at least one output becomes a **batch recipe**: production adds its outputs to stock instead of the recipe item itself. Example: Chicken Dum Biryani batch → Biryani rice 10 kg (40%), Biryani chicken piece 45 pcs (50%), Biryani aloo 30 pcs (10%).

## Prerequisites

- **Backend.** `AddEditRecipeItem`, `GetStockItemByIdForRecipe`, `GetRecipeListPagination` and `StockItemSuggestionForRecipe` extended; `GetBatchOutputSuggestion` added (see [`api-contract.md`](./api-contract.md)).
- **Data.** `RecipeOutput` table (see [`data-model.md`](./data-model.md)).
- **Depends on.** [01](./01-batch-output-items.md) — output items must exist. Can be built in parallel against the shared contract.

## Actors & preconditions

- Actor: a company user with `create_recipe` (new recipe) or `edit_recipe` (existing).
- Any recipe type (Semi-Finished or Finished) can have outputs (D16).

## Main flow

1. In the Recipe dialog, below the ingredients, an **Outputs** section shows the text "Leave empty for a normal recipe. Add outputs when one cooking makes several stock items." and an **＋ Add output** button.
2. Each output row: Output item * (`SearchableSelect` of the company's active prepared items, not already in the grid; its last choice **＋ New prepared item "typed text"** opens the Add Prepared Item dialog with that name, and the saved item fills the row — shown with `create_batch_output` only) · Default qty * per batch · Unit (the item's main unit, read-only) · Cost share % * · Planned cost (batch cost × share, and per unit) · Remove.
3. A total line shows "Shares: 100.00%" in the success colour, or "Shares: 90.00% — must total 100%" in the error colour.
4. As soon as one output row exists, Yield % is set to 100 and read-only, with the hint "The outputs carry the yield on a batch recipe" (D4). The Cost card shows **Batch cost** and the planned cost per output instead of a single cost per unit. Manual cost is hidden.
5. Save: the server checks everything Recipe already checks, plus the output rules (D2, D3, D8, D9). It saves ingredients and outputs in one transaction. Changed outputs are updated, new ones added, removed ones switched off (`IsActive = 0`). Message: "Recipe created" / "Recipe updated".
6. The Recipe list shows a **Batch** chip on batch recipes. The Cost / unit column shows "Batch ₹2,193.00 · 3 outputs".
7. The ingredient search on any recipe no longer offers batch recipes. Prepared items are offered.

## Alternative flows

- **Not a prepared item / other company / inactive.** "One or more outputs are not available".
- **Same item twice.** "Biryani rice is listed twice in outputs".
- **Output is also an ingredient.** "Biryani rice can't be both an ingredient and an output".
- **Quantity.** "Enter a default quantity above 0 for Biryani rice".
- **Share.** "Enter a cost share above 0 for Biryani rice" · "Cost shares must total 100% (now 90%)".
- **Too many.** "A recipe can have at most 20 outputs".
- **Recipe has history (D9).** "This recipe already has stock or productions. Create a new batch recipe instead." · "This batch recipe has productions and must keep at least one output."
- **Recipe already an ingredient (D14).** "This recipe is an ingredient of Paneer Masala. Remove it there before adding outputs."
- **Batch recipe as ingredient (Q5, D8).** "Chicken Dum Biryani batch is a batch recipe and can't be used as an ingredient".
- Every existing Recipe message still applies.

## Acceptance criteria

1. Saving the biryani example stores three active `RecipeOutput` rows with 10 / 45 / 30, 40 / 50 / 10, and yield 100.
2. Shares totalling 99.99 or 100.01 are refused with the total in the message; 33.33 + 33.33 + 33.34 is accepted.
3. Removing an output and saving sets that row inactive. Productions that used it keep their `ProductionOutput` rows.
4. Removing every output from a recipe that was never produced turns it back into a normal recipe. Yield becomes editable again and the Batch chip disappears.
5. A recipe with non-zero stock and a recipe with productions are refused as described; a Finished recipe can have outputs (D16).
6. A batch recipe can't be added as an ingredient: the search doesn't offer it, and a direct API call is refused.
7. An old client that sends no `outputs` field leaves the outputs unchanged.
8. Another company's output item id is refused; nothing is saved.
9. The Outputs grid works at 360 px: rows stack as cards, totals stay visible ([`ui-ux.md`](./ui-ux.md)).

## Platform notes

### RMS API

`POST /Setting/AddEditRecipeItem` (+ `outputs`), `GetStockItemByIdForRecipe` (+ `isBatch`, `outputs`), `GetRecipeListPagination` (+ `isBatch`, `outputCount`, `batchCost`), `StockItemSuggestionForRecipe` (batch recipes left out), new `GetBatchOutputSuggestion`. Existing permissions. See [`api-contract.md`](./api-contract.md).

### Data — Tenant DB

New `RecipeOutput`; `SP_AddEditRecipeItem` (outputs XML, new codes), `SP_GetStockItemByIdForRecipe`, `SP_GetRecipeListWithPagination` (leaves out prepared items; adds batch fields), `Sp_GetStockItemSuggestionforRecipe`, new `Sp_GetBatchOutputSuggestion`.

### Data — Central DB

Not touched.

### Integrations

Not touched.

### Admin dashboard

Recipe dialog → Outputs section; Recipe list chip. Layout in [`ui-ux.md`](./ui-ux.md).

## Configuration

None. Shares and quantities are data on each recipe.

## Out of scope

- Nested batches (an output that is itself a batch recipe) — refused by the item type.

## Open questions

None.

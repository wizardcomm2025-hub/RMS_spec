# 02 — Give a recipe its outputs — developer test cases

- Use case: [`../02-batch-recipe-outputs.md`](../02-batch-recipe-outputs.md)
- API: [`../api-contract.md`](../api-contract.md) · response shapes: [`project-overview.md` → API conventions](../../../project-overview.md#api-conventions)
- Data model: [`../data-model.md`](../data-model.md)
- Fixtures and tokens: [`README.md`](./README.md#test-data)

## Test cases

| ID | Category | Caller (token · Origin) | Request (what is manipulated) | Expected result |
|---|---|---|---|---|
| `BAT-02-D01` | Authentication | no token / `TOKEN_SA` · HOST-A | `AddEditRecipeItem` with outputs; `GetBatchOutputSuggestion` | 401; nothing written |
| `BAT-02-D02` | Permission | `TOKEN_U_STAFF` · HOST-A | same | "You don't have permission to perform this action." |
| `BAT-02-D03` | Company isolation | `TOKEN_A_ADMIN` · HOST-A | output `stockItemId` = OB | "One or more outputs are not available"; no recipe change |
| `BAT-02-D04` | Input validation | `TOKEN_A_ADMIN` · HOST-A | `defaultQty` 0 / −1 / 1e12; `costSharePct` 0 / −5 / 100.001; 21 outputs | Quantity / share / "A recipe can have at most 20 outputs" messages; nothing written |
| `BAT-02-D05` | Business-rule bypass | `TOKEN_A_ADMIN` · HOST-A | output = a raw material; output = GRAVY (normal recipe); output = the recipe itself | "One or more outputs are not available"; nothing written. Outputs on a Finished recipe are accepted (D16) |
| `BAT-02-D06` | Business-rule bypass | `TOKEN_A_ADMIN` · HOST-A | GRAVY ingredient line = BIRYANI-BATCH | "Chicken Dum Biryani batch is a batch recipe and can't be used as an ingredient" |
| `BAT-02-D07` | Business-rule bypass | `TOKEN_A_ADMIN` · HOST-A | add outputs to GRAVY (has stock) | "This recipe already has stock or productions. Create a new batch recipe instead." |
| `BAT-02-D08` | Over-posting | `TOKEN_A_ADMIN` · HOST-A | batch recipe with `yieldReport: 80`, `isManualCost: true` | Saved with yield 100, manual cost off |
| `BAT-02-D09` | Compatibility (AC 7) | `TOKEN_A_ADMIN` · HOST-A | edit BIRYANI-BATCH without an `outputs` field | Outputs unchanged; `outputs: []` on an unproduced copy removes them all |
| `BAT-02-D10` | Data | `TOKEN_A_ADMIN` · HOST-A | edit BIRYANI-BATCH: change B-RICE qty to 11, remove B-ALOO | B-RICE row updated in place; B-ALOO row `IsActive = 0`; no new row for B-RICE |
| `BAT-02-D11` | Concurrency | `TOKEN_A_ADMIN` · HOST-A | stale `updatedAt` | Stale message; outputs unchanged |
| `BAT-02-D12` | Reads | `TOKEN_A_ADMIN` · HOST-A | `GetStockItemByIdForRecipe` B-RICE; `GetRecipeListPagination`; `StockItemSuggestionForRecipe` "Chicken" | "Recipe not found"; no prepared item rows in the list, BIRYANI-BATCH has `isBatch: true, outputCount: 3`; suggestion has B-CHICKEN, not BIRYANI-BATCH |
| `BAT-02-D13` | Error hygiene | `TOKEN_A_ADMIN` · HOST-A | `outputs: [{ stockItemId: "x" }]` | Field or generic message; no SQL text |

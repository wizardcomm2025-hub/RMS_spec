# 03 — Record a batch production — developer test cases

- Use case: [`../03-record-batch-production.md`](../03-record-batch-production.md)
- API: [`../api-contract.md`](../api-contract.md) · response shapes: [`project-overview.md` → API conventions](../../../project-overview.md#api-conventions)
- Data model: [`../data-model.md`](../data-model.md)
- Fixtures and tokens: [`README.md`](./README.md#test-data)

## Test cases

| ID | Category | Caller (token · Origin) | Request (what is manipulated) | Expected result |
|---|---|---|---|---|
| `BAT-03-D01` | Authentication | no token / `TOKEN_SA` · HOST-A | `SaveProduction` batch body | 401; nothing written |
| `BAT-03-D02` | Permission | `TOKEN_U_STAFF` · HOST-A | `SaveProduction`, `GetProductionSheet` | Permission message |
| `BAT-03-D03` | Company isolation | `TOKEN_U1` · HOST-A | output id OB; location O1 | "Recipe outputs have changed. Reload the production sheet." / "Select one of your locations"; nothing written |
| `BAT-03-D04` | Business-rule bypass | `TOKEN_U1` · HOST-A | outputs missing B-ALOO; extra B-SPARE; B-RICE twice | Outputs-changed message; nothing written |
| `BAT-03-D05` | Input validation | `TOKEN_U1` · HOST-A | `actualQty` −1; all 0; 1e12 | "Actual quantity can't be negative for Biryani aloo" / "Enter at least one output quantity" / quantity message |
| `BAT-03-D06` | Business-rule bypass | `TOKEN_U1` · HOST-A | `outputs` sent for GRAVY | Refused as outputs-changed; GRAVY not produced |
| `BAT-03-D07` | Over-posting | `TOKEN_U1` · HOST-A | outputs with `totalCost`, `unitCost`, `costSharePct: 90` | Ignored; split 40 / 50 / 10 saved |
| `BAT-03-D08` | Data (AC 1) | `TOKEN_U1` · HOST-A | 1 batch, actuals 10 / 45 / 30 | `ProductionOutput` 3 rows, total costs 616.0000 / 770.0000 / 154.0000 sum = `FinalProductionCost`; `Stock` +10 / +45 / +30; BIRYANI-BATCH stock row untouched; ledger rows type Production |
| `BAT-03-D09` | Rounding | `TOKEN_U1` · HOST-A | overhead ₹0.01, actuals 10 / 45 / 30 | Output totals sum exactly to ₹1,540.01; last output takes the remainder |
| `BAT-03-D10` | Concurrency | `TOKEN_U1` · HOST-A | two parallel saves each needing 15 Kg CHICKEN (stock 20) | One saved, one "Not enough Chicken…"; outputs added once |
| `BAT-03-D11` | Old endpoint | `TOKEN_U1` · HOST-A | `AddEditProduction` with BIRYANI-BATCH | "Use New production to record a batch recipe."; nothing written |
| `BAT-03-D12` | Reads | `TOKEN_U1` · HOST-A | `GetProductionItems`, `GetProductionSheet`, `GetProductionDetail`, `GetProductionList` | `isBatch`, `outputCount: 3`, outputs arrays as in the contract |
| `BAT-03-D13` | Error hygiene | `TOKEN_U1` · HOST-A | `outputs: "abc"` | Field or generic message; no SQL text |

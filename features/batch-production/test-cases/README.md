# Test cases — Batch Production

Feature code `BAT`.

## Test data

| Name | What |
|---|---|
| CO-A, CO-B | Two companies on separate hosts HOST-A, HOST-B |
| CK, O1 | CO-A locations. U1 and A-ADMIN mapped to CK; nobody mapped to O1 except A-ADMIN |
| CHICKEN | CO-A raw material, Kg, last purchase ₹220 / Kg, CK stock 20 Kg |
| BASMATI | CO-A raw material, Kg, last purchase ₹110 / Kg, CK stock 20 Kg |
| B-RICE, B-CHICKEN, B-ALOO | CO-A prepared items, units Kg / Pcs / Pcs, location CK, stock 0 |
| B-SPARE | CO-A prepared item on no recipe, never used |
| BIRYANI-BATCH | CO-A Semi-Finished batch recipe: batch 1 Nos, yield 100; CHICKEN 5 Kg + BASMATI 4 Kg (batch cost ₹1,540); outputs B-RICE 10 Kg 40%, B-CHICKEN 45 Pcs 50%, B-ALOO 30 Pcs 10% |
| GRAVY | CO-A normal Semi-Finished recipe, produced before (has stock) |
| KUSHKA | CO-A Finished recipe with ingredient B-RICE 0.3 Kg |
| OB | CO-B prepared item |
| A-ADMIN | CO-A admin with every permission (`TOKEN_A_ADMIN`) |
| U1 | CO-A user with Production and Recipe permissions only (`TOKEN_U1`) |
| U-STAFF | CO-A user with no prepared item, recipe or product permissions (`TOKEN_U_STAFF`) |
| SA | SuperAdmin (`TOKEN_SA`) |

## Files

| Use case | Tester | Developer |
|---|---|---|
| 01 | [`01-batch-output-items.tester.md`](./01-batch-output-items.tester.md) | [`01-batch-output-items.developer.md`](./01-batch-output-items.developer.md) |
| 02 | [`02-batch-recipe-outputs.tester.md`](./02-batch-recipe-outputs.tester.md) | [`02-batch-recipe-outputs.developer.md`](./02-batch-recipe-outputs.developer.md) |
| 03 | [`03-record-batch-production.tester.md`](./03-record-batch-production.tester.md) | [`03-record-batch-production.developer.md`](./03-record-batch-production.developer.md) |
| 04 | [`04-output-cost.tester.md`](./04-output-cost.tester.md) | [`04-output-cost.developer.md`](./04-output-cost.developer.md) |

## Endpoint checklist

Every endpoint in [`../api-contract.md`](../api-contract.md) is covered for Authentication, Company isolation, SuperAdmin boundary, Permission, Input validation, Over-posting and Error hygiene. Concurrency applies to `AddEditBatchOutput` (stale token), `AddEditRecipeItem` (stale token) and `SaveProduction` (stock lock); read-only endpoints: n/a. Business-rule bypass applies to the save endpoints only.

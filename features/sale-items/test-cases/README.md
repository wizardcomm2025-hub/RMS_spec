# Test cases — Sale Items

Feature code `SAL`.

## Test data

| Name | What |
|---|---|
| CO-A, CO-B | Two companies (HOST-A, HOST-B) |
| B-RICE, B-CHICKEN, B-ALOO | CO-A prepared items: costs ₹61.60 / kg, ₹17.11 / pc, ₹5.13 / pc |
| BATCH | CO-A batch recipe "Chicken Dum Biryani batch" (outputs B-RICE, B-CHICKEN, B-ALOO), not on the POS |
| EGG | CO-A Semi-Finished recipe "Boiled egg", ₹6.21 / pc, not on the POS |
| FULL | CO-A Finished recipe "Chicken Biryani (full)", unit Plate: B-RICE 0.3 kg, B-CHICKEN 2, B-ALOO 1 — cost ₹57.83; one size Regular ₹150 (Menu), menu section Main Course |
| PANEER | CO-A Finished recipe "Paneer Tikka", unit Plate, cost ₹74.10 / Plate, not on the POS |
| RAITA | CO-A Semi-Finished "Raita", ₹70.60 / L, on the POS (Add-on only ₹25) |
| SPECIAL | CO-A sale-only item "Special Chicken Biryani" (created in 07-T01) |
| GRAVY-KG | CO-A Finished recipe in kg, POS unit Plate, conversion 4, cost ₹300 / kg, no sizes |
| COKE | CO-A raw material, unit Bottle, last purchase ₹22 / bottle, not on the POS |
| RAITA-L | CO-A Semi-Finished recipe, unit L (alternate ml), cost ₹70.60 / L, not on the POS |
| OLD | CO-A inactive Finished recipe |
| LEGACY | CO-A Finished recipe with `SalesPrice` 120 and no sizes (before use case 06) |
| RB | CO-B Finished recipe |
| A-ADMIN | all permissions (`TOKEN_A_ADMIN`) |
| U-VIEW | `viewlist_sale_item` only (`TOKEN_U_VIEW`) |
| U-STAFF | no sale item permissions (`TOKEN_U_STAFF`) |
| `TOKEN_SA` | SuperAdmin token |

## Files

| Use case | Tester | Developer |
|---|---|---|
| 01 | [`01-view-sale-items.tester.md`](./01-view-sale-items.tester.md) | [`01-view-sale-items.developer.md`](./01-view-sale-items.developer.md) |
| 02 | [`02-edit-selling-fields.tester.md`](./02-edit-selling-fields.tester.md) | [`02-edit-selling-fields.developer.md`](./02-edit-selling-fields.developer.md) |
| 03 | [`03-selling-fields-moved.tester.md`](./03-selling-fields-moved.tester.md) | [`03-selling-fields-moved.developer.md`](./03-selling-fields-moved.developer.md) |
| 04 | [`04-add-raw-or-semi-finished.tester.md`](./04-add-raw-or-semi-finished.tester.md) | [`04-add-raw-or-semi-finished.developer.md`](./04-add-raw-or-semi-finished.developer.md) |
| 05 | [`05-sizes.tester.md`](./05-sizes.tester.md) | [`05-sizes.developer.md`](./05-sizes.developer.md) |
| 06 | [`06-move-prices-to-sizes.tester.md`](./06-move-prices-to-sizes.tester.md) | [`06-move-prices-to-sizes.developer.md`](./06-move-prices-to-sizes.developer.md) |
| 07 | [`07-new-sale-item.tester.md`](./07-new-sale-item.tester.md) | [`07-new-sale-item.developer.md`](./07-new-sale-item.developer.md) |

## Endpoint checklist

Every endpoint is covered for Authentication, Company isolation, SuperAdmin boundary, Permission, Input validation, Over-posting and Error hygiene. Concurrency applies to `SaveSaleItem` and `RemoveSaleItem` (edit token); Business-rule bypass to `SaveSaleItem`, `RemoveSaleItem` and the two `keepSelling` saves.

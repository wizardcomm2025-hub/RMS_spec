# 01 — Manage prepared items — tester test cases

- Use case: [`../01-batch-output-items.md`](../01-batch-output-items.md)
- Screen design: [`../ui-ux.md`](../ui-ux.md)
- Fixtures: [`README.md`](./README.md#test-data)

## Test cases

| ID | Covers | Precondition | Steps | Expected result |
|---|---|---|---|---|
| `BAT-01-T01` | AC 1, 5 | Fixtures loaded | Log in as A-ADMIN, open **Inventory → Prepared Items**. | Four rows: B-ALOO, B-CHICKEN, B-RICE, B-SPARE. Made by "Chicken Dum Biryani batch" on the first three, "Not on a recipe yet" on B-SPARE. Footer "1–4 of 4 prepared items". |
| `BAT-01-T02` | Main flow 3–4, AC 2 | — | Click **＋ Add Prepared Item**; Name "Biryani egg", Unit Pcs, Location CK; Save. Open Stock Check at CK. | Toast **Prepared item created**; row in the list. Stock Check at CK lists "Biryani egg" with 0. |
| `BAT-01-T03` | AC 3, 4 | — | Open Recipe, both tabs; then edit GRAVY and search "Biryani" in ingredients. | No prepared item on either Recipe tab. Ingredient search offers B-RICE, B-CHICKEN, B-ALOO, B-SPARE. |
| `BAT-01-T04` | Alt: name taken | — | Add "Chicken" (the raw material name). | **Item name already exists (Raw Material)**; dialog stays open. |
| `BAT-01-T05` | AC 6 | — | Switch off B-RICE. | Confirm, then **Remove Biryani rice from Chicken Dum Biryani batch before switching it off.**; still Active. |
| `BAT-01-T06` | AC 6 | — | Switch off B-SPARE; confirm. | **Prepared item deactivated**; status Inactive. |
| `BAT-01-T07` | AC 7 | — | Hover Delete on B-RICE; delete B-SPARE. | B-RICE: disabled, tooltip "In use: deactivate it instead". B-SPARE: **Prepared item deleted**, row gone. |
| `BAT-01-T08` | Unit lock | B-CHICKEN produced once (BAT-03-T02) | Edit B-CHICKEN. | Unit read-only with "Can't change: already in use". |
| `BAT-01-T09` | Permissions | — | Log in as U-STAFF. | Prepared Items not in the menu; opening `/admin/batch-output` shows the no-permission state. |
| `BAT-01-T11` | D15 | — | Click **＋ Add Prepared Item**; type Name "Biryani egg", Unit Pcs; untick every location; Save. Then record a production that makes it at CK and open Stock Check at CK. | Dialog shows Name, Unit, Category, Locations and a collapsed **More details**. **Prepared item created**. After the production, Stock Check at CK lists "Biryani egg" with the produced quantity. |
| `BAT-01-T10` | AC 9 | — | Open the list at 360 px, 768 px and 1920 px; filter to no match. | Phone cards at 360; no sideways page scroll; "No prepared items match these filters." with Clear filters. |

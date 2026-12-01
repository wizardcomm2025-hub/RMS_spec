# 01 — See sale items with food cost — tester test cases

- Use case: [`../01-view-sale-items.md`](../01-view-sale-items.md)
- Screen design: [`../ui-ux.md`](../ui-ux.md)
- Fixtures: [`README.md`](./README.md#test-data)

## Test cases

| ID | Covers | Precondition | Steps | Expected result |
|---|---|---|---|---|
| `SAL-01-T01` | AC 1 | — | Log in as A-ADMIN; open **POS Configuration → Sale Items**. | FULL: caption "Recipe" · Main Course · Menu · ₹150.00 · — · ₹57.83 · 38.6% · ₹92.17 · On POS; no expand arrow. |
| `SAL-01-T02` | AC 2 | — | Edit GRAVY-KG; look at the default size. | "Uses 0.25 kg of {GRAVY-KG}"; food cost ₹75.00. |
| `SAL-01-T03` | AC 3, D36 | BATCH has the three servings of use case 05 | Find BATCH; click "3 servings ▾" in its caption; click it again. | No arrow before the name; BATCH's name lines up with the rows above and below. Caption "Batch · 3 servings ▾"; price "₹90.00 – ₹550.00"; Food cost and Margin show low – high ranges; Food % is the highest serving's, tooltip "Highest of 3 servings"; Sold as shows one chip or "Mixed". First click: indented sub-rows Full plate / Half plate / Family pack with their figures and "▴"; second click hides them. |
| `SAL-01-T04` | AC 4 | — | Search "Coke", then the OLD recipe's name. | No rows for either. |
| `SAL-01-T05` | AC 4 (Q9) | PANEER and BATCH not added | Search "Paneer" and "Chicken Dum". | No rows: items appear only after **＋ Add sale item**. |
| `SAL-01-T06` | Filters | — | Kind = Prepared item; then Status = No price yet; then search "half"; then Clear filters. | Only B-RICE, B-CHICKEN, B-ALOO; then only unpriced items; then BATCH (size name match); then all. |
| `SAL-01-T07` | AC 6 | BATCH sized | Click **Export CSV**. | `sale-items-<today>.csv` with one line per size, e.g. "Chicken Dum Biryani batch — Half plate"; FULL as "Chicken Biryani (full)"; amounts with 2 decimals. |
| `SAL-01-T08` | Colour | FULL priced ₹90 | Look at FULL's Food %. | 64.3% in error colour with tooltip "Food cost is 64% of the price". |
| `SAL-01-T11` | Empty | A company with nothing added | Open Sale Items. | "Nothing on the POS yet. Add the dishes, items and combos you sell." with **＋ Add sale item**. |
| `SAL-01-T09` | Permissions | — | Log in as U-STAFF; then as U-VIEW. | U-STAFF: Sale Items not in the menu; route shows the no-permission state. U-VIEW: list without Edit, ⋯ or **＋ Add item to POS**. |
| `SAL-01-T10` | AC 8 | BATCH sized | Open at 360 px; tap **Show sizes** on BATCH; filter to no match. | Cards; sizes listed with price and food %; no sideways scroll; "No sale items match these filters." with Clear filters. |

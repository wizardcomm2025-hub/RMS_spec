# 04 — Add an existing item to the POS, or remove it — tester test cases

- Use case: [`../04-add-raw-or-semi-finished.md`](../04-add-raw-or-semi-finished.md)
- Screen design: [`../ui-ux.md`](../ui-ux.md)
- Fixtures: [`README.md`](./README.md#test-data)

## Test cases

| ID | Covers | Precondition | Steps | Expected result |
|---|---|---|---|---|
| `SAL-04-T01` | AC 2 | — | A-ADMIN: Sale Items → **＋ Add sale item** → *Sell an existing item* → "Coke" → **Next**; Price 40; Save. | Picker grouped Recipe / Batch / Prepared item / Stock item; dialog "Uses 1 Bottle of Coke"; **Sale item saved**; row COKE · Stock item · ₹40.00 · ₹22.00 · 55.0% · ₹18.00. |
| `SAL-04-T02` | AC 1 | — | Create Finished recipe "Veg Pulao" in Recipe; open Sale Items; then add it. | Not listed at first; after adding, listed with Kind "Recipe". |
| `SAL-04-T03` | AC 3 | — | Add RAITA-L; size "Bowl"; uses 100 ml; Price 30; Save. | Note "Sold per L. Add sizes to sell smaller amounts, e.g. 100 ml."; "= 0.100 L"; ₹7.06 · 23.5% · ₹22.94. |
| `SAL-04-T04` | AC 4 | COKE on the POS | Open the picker; search "Coke", "Special Chicken". | Neither offered. |
| `SAL-04-T05` | AC 5 | FULL on the POS | Row ⋯ → **Remove from POS**; confirm. | "Remove Chicken Biryani (full) from the POS? Its sizes, price and menu section are cleared. The item stays in Recipe."; **Removed from the POS**; FULL gone; unchanged in Recipe; offered again by the picker. |
| `SAL-04-T06` | AC 6 | PANEER not on the POS | Recipe → edit PANEER → click **Sale Items** in "Not on the POS yet — add it in Sale Items". | Sale Items opens with Add sale item open and Paneer Tikka picked. |
| `SAL-04-T07` | AC 7 | COKE priced ₹40 | Edit COKE in Raw Material (reorder level); save; open Sale Items. | COKE still ₹40.00. |
| `SAL-04-T08` | Permissions | — | Log in as U-VIEW. | No **＋ Add sale item**, no Edit, no ⋯. |

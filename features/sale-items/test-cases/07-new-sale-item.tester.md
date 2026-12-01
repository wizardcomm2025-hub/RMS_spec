# 07 — Create a new sale item or combo — tester test cases

- Use case: [`../07-new-sale-item.md`](../07-new-sale-item.md)
- Screen design: [`../ui-ux.md`](../ui-ux.md)
- Fixtures: [`README.md`](./README.md#test-data)

## Test cases

| ID | Covers | Precondition | Steps | Expected result |
|---|---|---|---|---|
| `SAL-07-T01` | Worked example, AC 1 | — | **＋ Add sale item** → *Create a new item / combo* → Name "Special Chicken Biryani" → **Next**; Price 220; **Choose what one serving uses**: Biryani rice 300 g, Biryani chicken piece 3, Boiled egg 1, Raita 100 ml; Save. | Title "New sale item — Special Chicken Biryani", caption "Sale-only"; figures ₹83.08 · 37.8% · ₹136.92; **Sale item saved**; row "Special Chicken Biryani · Sale-only". |
| `SAL-07-T02` | AC 2 | T01 | Open Recipe, Raw Material, Production → New, Purchase Order → add line, Requisition, Wastage, Stock Check, Stock Report; search "Special". | Not found anywhere. |
| `SAL-07-T03` | AC 3 | T01 | New sale item "Combo"; in the uses picker search "Special". | Not offered. |
| `SAL-07-T04` | Name | T01 | Create another "special chicken biryani"; then a blank name. | **Special Chicken Biryani already exists**; **Enter a name**. |
| `SAL-07-T05` | Rename | T01 | Edit SPECIAL; Name "Special Biryani"; Save. | Saved; list shows the new name. |
| `SAL-07-T06` | AC 5 | T01, SPECIAL in an add-on group | Row ⋯ → **Delete**; confirm. | "Delete Special Chicken Biryani? It is removed from the POS and its add-on groups. This can't be undone."; **Sale item deleted**; gone from Sale Items and the group; the name can be reused. |
| `SAL-07-T07` | Combo | — | New item "Biryani + Coke"; uses Biryani rice 0.3 kg, chicken 2, aloo 1, Coke 1; Price 199; Save. | Saved; food cost = sum of the four lines. |
| `SAL-07-T08` | D35 | — | ＋ Add sale item → Create a new item "Special Chicken Biryani"; open the Item picker. | The uses panel is closed; **Choose what one serving uses** opens it with one empty line. Groups in order: **Prepared items (n)** with captions "From Chicken Dum Biryani · ₹x / KG", then **Semi-Finished (n)**, **Raw Material (n)**, **Finished (n)**; each caption shows cost per unit. Picking rice 300 g fills Cost and the panel's Food cost. |

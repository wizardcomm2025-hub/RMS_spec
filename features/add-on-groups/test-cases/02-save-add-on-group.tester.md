# 02 — Add or edit an add-on group — tester test cases

- Use case: [`../02-save-add-on-group.md`](../02-save-add-on-group.md)
- Screen design: [`../ui-ux.md`](../ui-ux.md)
- Fixtures: [`README.md`](./README.md#test-data)

## Test cases

| ID | Covers | Precondition | Steps | Expected result |
|---|---|---|---|---|
| `AOG-02-T01` | Worked example, AC 1 | — | **＋ Add add-on group**; name Biryani extras; Customer picks = Optional — up to a limit, 3; **＋ Add add-on item** Chicken piece, Aloo, Boiled egg; egg price 12; Offered on Chicken Dum Biryani batch; Save. | Chicken price helper "From Sale Items"; egg helper "Sale Items: ₹15"; figures ₹17.11 / ₹42.89, ₹5.13 / ₹14.87, ₹6.21 / ₹5.79; sentence "Customer may pick up to 3 options, or none."; **Add-on group saved**. |
| `AOG-02-T02` | AC 2 | T01 | In Sale Items set Aloo add-on to ₹25; open Biryani extras. | Aloo shows ₹25 (from Sale Items); Egg still ₹12. |
| `AOG-02-T03` | AC 3 | — | New group Spice level; Required, exactly 1; **＋ Add choice** Mild, Medium, Hot (₹0); Offered on PANEER, VEG; Save. | Food cost / margin "—" for choices; saved; list "Exactly 1 · required", "2 items". |
| `AOG-02-T04` | AC 4 | — | Open the add-on item picker; search "Paneer". | Not offered (Menu item only). |
| `AOG-02-T05` | Rule | — | Up to 5 with 3 options; Save. Custom min 2 max 1. | On Save: "You have 3 options — add more, or lower the limit to 3"; Custom shows **Minimum can't be more than maximum** at once. |
| `AOG-02-T06` | Names | T01 | New group named "biryani extras"; Save. Two choices "Mild"; Save. | **Biryani extras already exists**; **Mild is listed twice**. |
| `AOG-02-T07` | D5 | T01 + ALOO changed to Menu item | Edit Biryani extras; Save. | Aloo row in error colour "No longer an add-on in Sale Items"; **Remove options that are no longer add-ons: Aloo**; after removing Aloo, saved. |
| `AOG-02-T08` | Stale | Open T01 in two tabs | Save in tab 1, then tab 2. | Tab 2: **This group was changed by someone else. Reload and try again.** |
| `AOG-02-T09` | Discard, order | — | Drag Egg to the top; close. | "Discard changes?"; after Save the list preview starts with Egg. |
| `AOG-02-T10` | AC 7 | — | Open the dialog at 360 px. | Options as cards; chips wrap; no sideways scroll. |
| `AOG-02-T11` | AC 7 (D11) | CHEESE (raw, Pcs, not on the POS) | New group; **＋ Add add-on item**; open the picker. Pick "Cheese slice"; Save without a price; then price 30; Save. | Picker has "Ready add-ons" (Chicken piece, Aloo, Egg) and "Not on the POS yet" (Cheese slice · Raw material · Pcs, Paneer Tikka · Menu item · ₹220); price helper "Becomes an add-on in Sale Items"; first **Enter a price for Cheese slice — it becomes its add-on price**; then saved. Sale Items now lists Cheese slice · Stock item · Add-on only · add-on ₹30. |

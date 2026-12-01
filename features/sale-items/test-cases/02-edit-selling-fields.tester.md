# 02 — Set an item's price and sizes — tester test cases

- Use case: [`../02-edit-selling-fields.md`](../02-edit-selling-fields.md)
- Screen design: [`../ui-ux.md`](../ui-ux.md)
- Fixtures: [`README.md`](./README.md#test-data)

## Test cases

| ID | Covers | Precondition | Steps | Expected result |
|---|---|---|---|---|
| `SAL-02-T01` | Main flow 1–2 | — | A-ADMIN: Edit PANEER. | Title "Edit sale item — Paneer Tikka", caption "Recipe · cost ₹74.10 per Plate"; one row: Size blank (placeholder "e.g. Full plate"), Sold as "Menu item", Price blank, no Add-on price column, One serving uses 1 Plate, Food cost ₹74.10, Food % and Margin "—". No PosPro variant field. |
| `SAL-02-T02` | AC 1 | T01 | Size Full plate, Price 220; **＋ Add size**; Size Half plate, uses 0.5, Price 130; Save. | Half row: ₹37.05 · 28.5% · ₹92.95; **Sale item saved**; list row "Recipe · 2 sizes", "₹130.00 – ₹220.00". |
| `SAL-02-T03` | AC 4 | T02 | Edit PANEER; 🗑 on Half plate; confirm; Save. | "Remove the Half plate size? It is no longer sold on the POS"; saved; row back to one size ₹220.00. |
| `SAL-02-T04` | AC 5 | — | Edit B-CHICKEN; Sold as **Menu + add-on**; Price 70; Add-on price 60; Save. | Add-on price column appears; row figures use ₹70; saved as Both; list shows ₹70.00 and ₹60.00. |
| `SAL-02-T05` | Add-on only | — | Sold as **Add-on only**; Save with Add-on price blank; then Add-on price 0; Save. | Price shows "—"; first **Enter the add-on price**; then saved as Add-on, status On POS. |
| `SAL-02-T06` | Name | T02 | Clear the Half plate serving name; Save. Then name both "Full plate"; Save. | **Name each serving**; then **Full plate is already a serving of this item**; the row is highlighted. |
| `SAL-02-T07` | Price | — | Price -5; then 12.345. | **Enter a price of 0 or more** both times. |
| `SAL-02-T08` | Limit | — | Add servings until 10. | **＋ Add serving** disabled with tooltip "An item can have at most 10 servings". |
| `SAL-02-T09` | Stale | Open FULL in two tabs | Save a price in tab 1, then in tab 2. | Tab 2: **This item was changed by someone else. Reload and try again.** |
| `SAL-02-T10` | Discard, phone | — | Change a price; close. Open at 360 px. | "Discard changes?" prompt; at 360 px each size is a card with no sideways scroll. |
| `SAL-02-T11` | D34 | — | Edit an item with one serving (Regular). Click **＋ Add serving**, then again. Focus a name; click chip **Large**. | Column reads **Serving**; first row shows "Regular" (not blank). First click: rows "Full" and "Half" (Half selected). Second click: "Serving 3". The chip sets the focused name to "Large". |

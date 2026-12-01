# 03 — Selling fields leave the Recipe and Prepared Item dialogs — tester test cases

- Use case: [`../03-selling-fields-moved.md`](../03-selling-fields-moved.md)
- Screen design: [`../ui-ux.md`](../ui-ux.md) §3
- Fixtures: [`README.md`](./README.md#test-data)

## Test cases

| ID | Covers | Precondition | Steps | Expected result |
|---|---|---|---|---|
| `SAL-03-T01` | Main flow 1, AC 3 | — | Edit FULL in Recipe. | No Price, Menu section or Veg fields; line "Sold at ₹150.00 · Main Course · Non-veg — edit in **Sale Items**"; the link opens Sale Items. |
| `SAL-03-T02` | AC 1 | — | Rename FULL; save; open Sale Items. | Price still ₹150.00, Main Course. |
| `SAL-03-T03` | AC 2 | — | Add a new Finished recipe without price or menu section; save. | **Recipe created**; it shows on Sale Items as "No price yet". |
| `SAL-03-T04` | Main flow 2 | — | Edit B-CHICKEN in Prepared Items. | No Selling on the POS fields; line "Sold at ₹70.00 · Extras — edit in **Sale Items**". |

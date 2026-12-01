# 03 — Record a batch production — tester test cases

- Use case: [`../03-record-batch-production.md`](../03-record-batch-production.md)
- Screen design: [`../ui-ux.md`](../ui-ux.md)
- Fixtures: [`README.md`](./README.md#test-data)

## Test cases

| ID | Covers | Precondition | Steps | Expected result |
|---|---|---|---|---|
| `BAT-03-T01` | Main flow 1–2 | — | Log in as U1. Production → New production; pick Chicken Dum Biryani batch, CK, quantity 1. | Item has the Batch chip; label "Batches", hint "1 batch = 1 Nos". Ingredients CHICKEN 5 Kg, BASMATI 4 Kg. Outputs: standard 10 / 45 / 30, actual prefilled the same; footer Final ₹1,540.00 · "3 outputs". |
| `BAT-03-T02` | AC 1 | T01 | Save; confirm. | Confirm text "Record 1 batch of Chicken Dum Biryani batch at Central Kitchen? Ingredients go out of stock and 3 outputs go into stock now. The production can't be changed later." Toast **Production of 1 batch Chicken Dum Biryani batch saved**; view page outputs ₹616.00 / ₹61.60, ₹770.00 / ₹17.11, ₹154.00 / ₹5.13. Stock at CK: B-RICE 10, B-CHICKEN 45, B-ALOO 30, CHICKEN 15, BASMATI 16. |
| `BAT-03-T03` | Q3, AC 9 | New production as T01 | Chicken actual 40; then 41. | 40: warning colour and "40 Pcs is 11% below the standard 45 Pcs"; ₹19.25 / unit. 41 (8.9%): no warning. Save still enabled. |
| `BAT-03-T04` | AC 2 | New production as T01 | Aloo actual 0; Save; confirm. | Rice ₹684.44 / ₹68.44, chicken ₹855.56 / ₹19.01, aloo ₹0.00; B-ALOO stock unchanged. |
| `BAT-03-T05` | All zero | New production as T01 | All actuals 0. | Save disabled; "Enter at least one output quantity". |
| `BAT-03-T06` | AC 3 | After T02 | Open Stock Report at CK for Chicken Dum Biryani batch. | 0 (never rises). |
| `BAT-03-T07` | AC 4 | CHICKEN stock 3 Kg | New production 1 batch. | "Only 3 Kg in stock" on CHICKEN; saving refused **Not enough Chicken at Central Kitchen: 3 Kg in stock, 5 Kg needed**. |
| `BAT-03-T08` | AC 7 | — | Record a GRAVY production. | Same screen and result as before the change; no Outputs table. |
| `BAT-03-T09` | AC 10 | After T02 | Open the list; open the view; Print. | List row "Chicken Dum Biryani batch" + "3 outputs", Unit ₹ "—". View and PDF show the Outputs table. |
| `BAT-03-T10` | AC 10 | — | New production for the batch at 360 px. | Outputs table scrolls sideways with the output name pinned; footer wraps above full-width buttons. |

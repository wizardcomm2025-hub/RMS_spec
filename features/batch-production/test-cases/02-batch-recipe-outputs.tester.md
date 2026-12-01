# 02 — Give a recipe its outputs — tester test cases

- Use case: [`../02-batch-recipe-outputs.md`](../02-batch-recipe-outputs.md)
- Screen design: [`../ui-ux.md`](../ui-ux.md)
- Fixtures: [`README.md`](./README.md#test-data)

## Test cases

| ID | Covers | Precondition | Steps | Expected result |
|---|---|---|---|---|
| `BAT-02-T01` | AC 1 | — | Log in as A-ADMIN. Recipe → ＋ Add Recipe, Semi-Finished "Test batch", batch 1 Nos, CHICKEN 5 Kg + BASMATI 4 Kg. Add outputs B-RICE 10 / 40, B-CHICKEN 45 / 50, B-ALOO 30 / 10. Save. | Yield shows 100, read-only, with "The outputs carry the yield on a batch recipe". Planned cost ₹616.00 · ₹61.60 / Kg, ₹770.00 · ₹17.11 / Pcs, ₹154.00 · ₹5.13 / Pcs; "Shares: 100.00%". Toast **Recipe created**; list row has the **Batch** chip and "Batch ₹1,540.00 · 3 outputs". |
| `BAT-02-T02` | AC 2 | Test batch open | Change B-ALOO share to 9.99; Save. | "Shares: 99.99% — must total 100%" in error colour; **Cost shares must total 100% (now 99.99%)**. |
| `BAT-02-T03` | Alt: twice, ingredient | — | Add B-RICE as a second output row; then add B-RICE as an ingredient. | B-RICE isn't offered a second time in Outputs. Saving with B-RICE as ingredient: **Biryani rice can't be both an ingredient and an output**. |
| `BAT-02-T04` | AC 3, 4 | Test batch never produced | Remove all outputs; Save. | **Recipe updated**; Batch chip gone; Yield editable again. |
| `BAT-02-T05` | AC 5 | — | Edit GRAVY; add output B-SPARE 1 / 100; Save. | **This recipe already has stock or productions. Create a new batch recipe instead.** |
| `BAT-02-T06` | AC 5, D16 | — | Open a Finished recipe. | Outputs section shown (step 7), same as on a Semi-Finished recipe. |
| `BAT-02-T07` | AC 6 | — | Edit GRAVY; search "Chicken Dum" in ingredients. | BIRYANI-BATCH not offered. |
| `BAT-02-T08` | Removing the last output | BIRYANI-BATCH produced once | Remove all three outputs; Save. | **This batch recipe has productions and must keep at least one output.** |
| `BAT-02-T09` | Empty picker | No active prepared items (test copy) | Click ＋ Add output, open the picker. | "No prepared items yet. Add them on Inventory → Prepared Items." with a working link. |
| `BAT-02-T11` | Add from the dropdown | A-ADMIN | In a recipe's Outputs, type "Biryani egg" in Output item; pick **＋ New prepared item "Biryani egg"**; choose Unit Pcs; Save. | Add Prepared Item dialog opens with Name "Biryani egg"; **Prepared item created**; the row now shows Biryani egg (Pcs). As U-STAFF with recipe rights only, the choice isn't shown. |
| `BAT-02-T10` | AC 9 | — | Open BIRYANI-BATCH at 360 px. | Output rows shown as cards; total bar visible; no sideways page scroll. |

# 05 — Sell one cooked batch in several sizes — tester test cases

- Use case: [`../05-sizes.md`](../05-sizes.md)
- Screen design: [`../ui-ux.md`](../ui-ux.md)
- Fixtures: [`README.md`](./README.md#test-data)

## Test cases

| ID | Covers | Precondition | Steps | Expected result |
|---|---|---|---|---|
| `SAL-05-T01` | Main flow 1–2 | — | A-ADMIN: Sale Items; find BATCH; Edit. | Row caption "Batch", "No price yet"; the table has one row with **Choose what one serving uses**; its sub-row Item picker shows B-RICE, B-CHICKEN, B-ALOO under "From this batch", Boiled egg under "Other items", and not BATCH. |
| `SAL-05-T02` | AC 1, AC 3 | T01 | Size Full plate; ₹150; uses (sub-row) Biryani rice 300 g, chicken 2, aloo 1, Boiled egg 1; **＋ Add size** Half plate ₹90 (rice 150 g, chicken 1, aloo 1, remove egg); **＋ Add size** Family pack ₹550 (rice 1.2 kg, chicken 8, aloo 4, egg 4); Save. | "= 0.300 kg" under 300 g; row figures ₹64.04 · 42.7% · ₹85.96 / ₹31.48 · 35.0% · ₹58.52 / ₹256.16 · 46.6% · ₹293.84; **Sale item saved**; row "Batch · 3 sizes", "₹90.00 – ₹550.00", On POS. |
| `SAL-05-T03` | AC 2 | T02 | Open Recipe and Production → New. | No new recipes; Production still offers "Chicken Dum Biryani batch" as one item. |
| `SAL-05-T04` | No line | — | Edit BATCH; Price 100 without choosing uses; Save. | **Choose what one serving uses** on the row (the uses panel opens). |
| `SAL-05-T05` | AC 6 | T02 | Open at 360 px; Show sizes; tap Half plate. | Card lists the three sizes; dialog full screen, focused on Half plate, uses lines as cards. |

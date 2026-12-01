# 04 — Cost of an output item — tester test cases

- Use case: [`../04-output-cost.md`](../04-output-cost.md)
- Screen design: [`../ui-ux.md`](../ui-ux.md)
- Fixtures: [`README.md`](./README.md#test-data)

## Test cases

| ID | Covers | Precondition | Steps | Expected result |
|---|---|---|---|---|
| `BAT-04-T01` | AC 1 | No production yet | Log in as A-ADMIN; open Prepared Items. | B-RICE "₹61.60 / Kg" with chip **Planned**. |
| `BAT-04-T02` | AC 3 | No production yet | Open KUSHKA in Recipe. | B-RICE line 0.3 Kg → ₹18.48, Planned chip. |
| `BAT-04-T03` | AC 2 | Production on 24 Nov 2026 with chicken actual 44 | Open Prepared Items. | B-CHICKEN "₹17.50 / Pcs" with **Last production · 24 Nov 2026**. |
| `BAT-04-T04` | AC 4 | T03, then a production dated 22 Nov 2026 with chicken 50 | Open Prepared Items. | B-CHICKEN still ₹17.50 · 24 Nov 2026. |
| `BAT-04-T05` | AC 5 | — | Open GRAVY and a raw material. | Costs equal to before the change. |
| `BAT-04-T06` | No cost | B-SPARE on no recipe, never produced | Open Prepared Items. | B-SPARE "No cost" in warning text. |

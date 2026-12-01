# 04 — Cost of an output item — developer test cases

- Use case: [`../04-output-cost.md`](../04-output-cost.md)
- API: [`../api-contract.md`](../api-contract.md) · response shapes: [`project-overview.md` → API conventions](../../../project-overview.md#api-conventions)
- Data model: [`../data-model.md`](../data-model.md)
- Fixtures and tokens: [`README.md`](./README.md#test-data)

No endpoint of its own: cases call the function in SSMS and the endpoints that return `unitCost`. Authentication, permission and company cases are covered by 01–03 (n/a here).

## Test cases

| ID | Category | Caller | Request | Expected result |
|---|---|---|---|---|
| `BAT-04-D01` | Planned | SSMS | `SELECT dbo.fn_GetItemUnitCost(B-RICE, CO-A, 0)` before any production | 61.6000; `fn_GetItemCostSource` → Planned, no date |
| `BAT-04-D02` | Last production | SSMS | after a production with chicken actual 44 | B-CHICKEN 17.5000; source LastProduction, that date |
| `BAT-04-D03` | Zero skipped | SSMS | latest production had B-ALOO 0, an older one 30 | B-ALOO cost from the older production |
| `BAT-04-D04` | Ordering | SSMS | production dated 22 Nov saved after one dated 24 Nov | Cost from 24 Nov |
| `BAT-04-D05` | Several recipes (D7) | SSMS | B-RICE also on "Veg batch" (name sorts first) with a different share, no production | Planned from Veg batch |
| `BAT-04-D06` | Company | SSMS | `fn_GetItemUnitCost(B-RICE, CO-B, 0)` | 0 |
| `BAT-04-D07` | Regression | SSMS | raw CHICKEN, recipe GRAVY | Same values as before the function change |
| `BAT-04-D08` | API | `TOKEN_A_ADMIN` · HOST-A | `GetBatchOutputList`, `StockItemSuggestionForRecipe` | `unitCost`, `costSource`, `costDate` match D01–D02 |

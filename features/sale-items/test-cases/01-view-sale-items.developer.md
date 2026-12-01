# 01 — See sale items with food cost — developer test cases

- Use case: [`../01-view-sale-items.md`](../01-view-sale-items.md)
- API: [`../api-contract.md`](../api-contract.md) · response shapes: [`project-overview.md` → API conventions](../../../project-overview.md#api-conventions)
- Fixtures and tokens: [`README.md`](./README.md#test-data)

## Test cases

| ID | Category | Caller (token · Origin) | Request | Expected result |
|---|---|---|---|---|
| `SAL-01-D01` | Authentication | none / expired / tampered / `TOKEN_SA` · HOST-A | `GetSaleItemList`, `GetSaleItemSizes` | 401 |
| `SAL-01-D02` | Permission | `TOKEN_U_STAFF` · HOST-A | `GetSaleItemList` | "You don't have permission to perform this action." |
| `SAL-01-D03` | Company isolation | `TOKEN_A_ADMIN` · HOST-A | `search`: RB's name; `GetSaleItemSizes` with RB's id | No rows / "Item not found" |
| `SAL-01-D04` | Data | `TOKEN_A_ADMIN` · HOST-A | default | FULL `sizeCount: 1, salesPrice: 150, foodCost: 57.83, margin: 92.17, onPos: true`; no PANEER / BATCH rows before they are added (Q9); no OLD / COKE rows |
| `SAL-01-D05` | Data | `TOKEN_A_ADMIN` · HOST-A | BATCH sized | `kind: "Batch", sizeCount: 3, minPrice: 90, maxPrice: 550, salesPrice: null, foodCost: null` |
| `SAL-01-D06` | Export (D8) | `TOKEN_A_ADMIN` · HOST-A | `export: true, pageSize: 25` | One row per size of every match (BATCH 3 rows, FULL 1); not paged |
| `SAL-01-D07` | Input validation | `TOKEN_A_ADMIN` · HOST-A | `pageSize: 0 / -1 / 10000`, `saleType: "X"`, `status: "X"`, `kind: "X"` | Page size clamped; unknown filters ignored; no error |
| `SAL-01-D08` | Injection | `TOKEN_A_ADMIN` · HOST-A | `search` with `%`, `_`, `[` and a quote | Searched literally; no SQL error text |

# 04 — Add an existing item to the POS, or remove it — developer test cases

- Use case: [`../04-add-raw-or-semi-finished.md`](../04-add-raw-or-semi-finished.md)
- API: [`../api-contract.md`](../api-contract.md) · response shapes: [`project-overview.md` → API conventions](../../../project-overview.md#api-conventions)
- Fixtures and tokens: [`README.md`](./README.md#test-data)

## Test cases

| ID | Category | Caller (token · Origin) | Request | Expected result |
|---|---|---|---|---|
| `SAL-04-D01` | Authentication | none / `TOKEN_SA` · HOST-A | `GetSaleItemCandidates`, `RemoveSaleItem` | 401 |
| `SAL-04-D02` | Permission | `TOKEN_U_VIEW` · HOST-A | both | Permission message; nothing changed |
| `SAL-04-D03` | Data | `TOKEN_A_ADMIN` · HOST-A | `SaveSaleItem` COKE with one size Regular Menu 40, line COKE 1 | One `SaleItemSize`, `SalesPrice = 40.00`; listed `kind: "Stock", foodCost: 22.00` |
| `SAL-04-D04` | Data (D29) | `TOKEN_A_ADMIN` · HOST-A | `RemoveSaleItem` FULL (Finished recipe) | Sizes `IsActive = 0`; `SalesPrice`, `MenuSectionId` NULL; StockItem otherwise unchanged; FULL back in candidates |
| `SAL-04-D05` | Candidates (D31) | `TOKEN_A_ADMIN` · HOST-A | `GetSaleItemCandidates` empty search | Recipe, Batch, BatchOutput, Stock kinds with no active size; no sale-only items, nothing already on the POS |
| `SAL-04-D06` | Company isolation | `TOKEN_A_ADMIN` · HOST-A | candidates search for CO-B items; save / remove CO-B id | Not offered; "Item not found" |
| `SAL-04-D07` | Business rule | `TOKEN_A_ADMIN` · HOST-A | `GetSaleItemDetail` `candidate: true` for an item already on the POS | Detail of its sizes (no default size); a save with a stale token is refused |
| `SAL-04-D08` | Concurrency | `TOKEN_A_ADMIN` · HOST-A | stale `updatedAt` on remove | Stale message; unchanged |

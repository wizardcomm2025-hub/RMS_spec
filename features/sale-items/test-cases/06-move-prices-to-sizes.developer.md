# 06 — Move existing prices into a "Regular" size — developer test cases

- Use case: [`../06-move-prices-to-sizes.md`](../06-move-prices-to-sizes.md)
- API: [`../api-contract.md`](../api-contract.md) · response shapes: [`project-overview.md` → API conventions](../../../project-overview.md#api-conventions)
- Fixtures and tokens: [`README.md`](./README.md#test-data)

## Test cases

| ID | Category | Caller (token · Origin) | Request | Expected result |
|---|---|---|---|---|
| `SAL-06-D01` | Data | SSMS | Run the script on a tenant with LEGACY, a prepared item with `SaleType` Both / 70 / 60, and a raw item with `SalesPrice` but no `SaleType` | LEGACY: one size Menu 120 with line LEGACY (`Qty = 1 / Conversion`, or 1); prepared item: one size Both 70 / 60; raw item skipped and printed |
| `SAL-06-D02` | Re-run | SSMS | Run twice | Second run inserts 0 rows |
| `SAL-06-D03` | No `SaleType` column | SSMS | Tenant without `StockItem.SaleType` / `AddOnPrice` | Script runs; sizes are Menu with no add-on price |
| `SAL-06-D04` | Untouched | SSMS | Compare `StockItem` before / after | No `StockItem` column changed |

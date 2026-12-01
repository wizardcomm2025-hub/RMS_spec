# 05 — Sell one cooked batch in several sizes — developer test cases

- Use case: [`../05-sizes.md`](../05-sizes.md)
- API: [`../api-contract.md`](../api-contract.md) · response shapes: [`project-overview.md` → API conventions](../../../project-overview.md#api-conventions)
- Fixtures and tokens: [`README.md`](./README.md#test-data)

## Test cases

| ID | Category | Caller (token · Origin) | Request | Expected result |
|---|---|---|---|---|
| `SAL-05-D01` | Data | `TOKEN_A_ADMIN` · HOST-A | `GetSaleItemDetail` BATCH (no sizes) | `kind: "Batch"`, one default size `sizeId: 0, sizeName: "Regular", lines: []`; `outputs` = B-RICE, B-CHICKEN, B-ALOO |
| `SAL-05-D02` | Data | `TOKEN_A_ADMIN` · HOST-A | `SaveSaleItem` BATCH with the worked example | Detail returns Full 64.04 / 42.69, Half 31.48 / 34.98, Family 256.16 / 46.57; `StockItem.SalesPrice = 150.00` |
| `SAL-05-D03` | Units | `TOKEN_A_ADMIN` · HOST-A | line B-RICE `qty: 300, uom: "g"` | `Qty = 0.3000`, `EnteredQty = 300`, `EnteredUom = 'g'` |
| `SAL-05-D04` | Business-rule bypass | `TOKEN_A_ADMIN` · HOST-A | line with BATCH itself; line with another batch recipe | "One or more items are not available"; nothing written |
| `SAL-05-D05` | Data | `TOKEN_A_ADMIN` · HOST-A | `GetSaleItemList` after D02 | BATCH `sizeCount: 3, minPrice: 90, maxPrice: 550, onPos: true` |

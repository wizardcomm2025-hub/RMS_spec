# 02 — Set an item's price and sizes — developer test cases

- Use case: [`../02-edit-selling-fields.md`](../02-edit-selling-fields.md)
- API: [`../api-contract.md`](../api-contract.md) · response shapes: [`project-overview.md` → API conventions](../../../project-overview.md#api-conventions)
- Fixtures and tokens: [`README.md`](./README.md#test-data)

## Test cases

| ID | Category | Caller (token · Origin) | Request | Expected result |
|---|---|---|---|---|
| `SAL-02-D01` | Authentication | none / `TOKEN_SA` · HOST-A | `SaveSaleItem`, `GetSaleItemDetail` | 401 |
| `SAL-02-D02` | Permission | `TOKEN_U_VIEW` · HOST-A | `SaveSaleItem` | Permission message; nothing changed |
| `SAL-02-D03` | Company isolation | `TOKEN_A_ADMIN` · HOST-A | `stockItemId: RB`; a size line with a CO-B item; `sizeId` of a CO-B size | "Item not found" / "One or more items are not available"; nothing written |
| `SAL-02-D04` | Business-rule bypass | `TOKEN_A_ADMIN` · HOST-A | `stockItemId`: OLD; a line with BATCH | "Item not found" / "One or more items are not available" |
| `SAL-02-D05` | Input validation | `TOKEN_A_ADMIN` · HOST-A | `sizes: []`; 11 sizes; name "" / 51 chars / duplicate; 0 / 21 lines; qty 0 / −1; same item twice; `price: -1 / 1e9 / 1.234`; `saleType: "X"`; AddOn with no add-on price; CO-B `menuSectionId` | Matching messages naming the size; nothing written |
| `SAL-02-D06` | Units | `TOKEN_A_ADMIN` · HOST-A | RAITA-L line `qty: 100, uom: "ml"` | Stored `Qty = 0.1000` (L); `EnteredQty = 100`, `EnteredUom = 'ml'` |
| `SAL-02-D07` | Over-posting | `TOKEN_A_ADMIN` · HOST-A | body + `stockItemName`, `purchaseCost`, `inventoryTypeId`, `companyId`, size `foodCost`, `isActive: false` | Ignored; server computes cost |
| `SAL-02-D08` | Data (D21, D22) | `TOKEN_A_ADMIN` · HOST-A | PANEER: Full 220, Half 130; then resend with only Full | First save: 2 active sizes, `StockItem.SalesPrice = 220.00`, `UpdatedAt` moved. Second: Half `IsActive = 0`, row kept |
| `SAL-02-D09` | Concurrency | `TOKEN_A_ADMIN` · HOST-A | stale / missing `updatedAt`; two saves with the same token at once | Stale message; the second save gets Stale; one consistent result |
| `SAL-02-D10` | Error hygiene | `TOKEN_A_ADMIN` · HOST-A | `stockItemId: "abc"`; malformed `sizes` | Field or generic message; no SQL text |

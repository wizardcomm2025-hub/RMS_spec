# 07 — Create a new sale item or combo — developer test cases

- Use case: [`../07-new-sale-item.md`](../07-new-sale-item.md)
- API: [`../api-contract.md`](../api-contract.md) · response shapes: [`project-overview.md` → API conventions](../../../project-overview.md#api-conventions)
- Fixtures and tokens: [`README.md`](./README.md#test-data)

## Test cases

| ID | Category | Caller (token · Origin) | Request | Expected result |
|---|---|---|---|---|
| `SAL-07-D01` | Data | `TOKEN_A_ADMIN` · HOST-A | `SaveSaleItem` `{ stockItemId: null, itemName: "Special Chicken Biryani", sizes: [worked example] }` | New `SaleOnlyItem` row (no `StockItem` row); sizes and lines saved with its id; response `stockItemId` = the new `SaleOnlyItemId` |
| `SAL-07-D02` | Input validation | `TOKEN_A_ADMIN` · HOST-A | `itemName` "" / 101 chars / an existing name (any case); sizes with no lines | `Enter a name` / `Use up to 100 characters` / `… already exists` / `Add at least one line to Regular`; nothing written |
| `SAL-07-D03` | Business-rule bypass | `TOKEN_A_ADMIN` · HOST-A | a line using SPECIAL (sale-only) or BATCH (batch recipe) | "One or more items are not available" |
| `SAL-07-D04` | Isolation from inventory (D33) | `TOKEN_A_ADMIN` · HOST-A | Recipe ingredient suggestion, PO / requisition / transfer / wastage / stock-check item pickers, stock reports, with search "Special" | No SPECIAL row in any response |
| `SAL-07-D05` | Delete (D29) | `TOKEN_A_ADMIN` · HOST-A | `RemoveSaleItem` SPECIAL | `IsDeleted = 1`, `IsActive = 0`; sizes off; `AddOnGroupItem` / `AddOnGroupOption` rows for it switched off; "Sale item deleted" |
| `SAL-07-D06` | Company isolation | `TOKEN_B_ADMIN` · HOST-B | list / detail / save with SPECIAL's id; create "Special Chicken Biryani" in CO-B | Not found; CO-B create succeeds (names are per company) |
| `SAL-07-D07` | Over-posting | `TOKEN_A_ADMIN` · HOST-A | body + `isSaleOnly: false`, `inventoryTypeId`, `companyId` | Ignored |
| `SAL-07-D08` | Empty id format | `TOKEN_A_ADMIN` · HOST-A | `/Setting/SaveSaleItem` with `stockItemId: "00000000-0000-0000-0000-000000000000"`, `itemName: "Kawshik Special Biriyani"`, one serving with lines; then the same body with `stockItemId: ""` | First: `{ Status: true, Message: "Sale item saved" }` with the new `stockItemId`. Second: HTTP 400 validation problem "The JSON value could not be converted to System.Guid" (the screen always sends the empty GUID) |

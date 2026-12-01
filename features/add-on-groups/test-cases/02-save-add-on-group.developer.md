# 02 — Add or edit an add-on group — developer test cases

- Use case: [`../02-save-add-on-group.md`](../02-save-add-on-group.md)
- API: [`../api-contract.md`](../api-contract.md) · response shapes: [`project-overview.md` → API conventions](../../../project-overview.md#api-conventions)
- Fixtures and tokens: [`README.md`](./README.md#test-data)

## Test cases

| ID | Category | Caller (token · Origin) | Request | Expected result |
|---|---|---|---|---|
| `AOG-02-D01` | Authentication | none / `TOKEN_SA` · HOST-A | `SaveAddOnGroup`, `GetAddOnGroupDetail`, `GetAddOnCandidates` | 401 |
| `AOG-02-D02` | Permission | `TOKEN_U_VIEW` · HOST-A | `SaveAddOnGroup` with `groupId: 0` and with an id | Permission message; nothing written |
| `AOG-02-D03` | Company isolation | `TOKEN_A_ADMIN` · HOST-A | `groupId` of CO-B; option `sizeId: B-CHK`; item of CO-B | "Add-on group not found" / "One or more add-on items are not available" / "One or more items are not available"; nothing written |
| `AOG-02-D04` | Business-rule bypass | `TOKEN_A_ADMIN` · HOST-A | option size of PANEER (Menu item); an inactive size; 11th group on one item | Refused with the matching message |
| `AOG-02-D05` | Input validation | `TOKEN_A_ADMIN` · HOST-A | name "" / 61 chars; `minSelect: -1 / 21`; `maxSelect: 0`; 0 / 31 options; `optionType: "X"`; choice without name; price -1 / 1.234; same size twice; 201 items | Matching messages; nothing written |
| `AOG-02-D06` | Over-posting | `TOKEN_A_ADMIN` · HOST-A | body + `companyId`, `foodCost`, `isDeleted`, option `needsAttention` | Ignored |
| `AOG-02-D07` | Data (D6) | `TOKEN_A_ADMIN` · HOST-A | Edit T01 keeping Chicken (same `optionId`), removing Aloo, adding Mild | Chicken row kept; Aloo `IsActive = 0`; Mild inserted; `UpdatedAt` moved; item list replaced |
| `AOG-02-D08` | Price override | `TOKEN_A_ADMIN` · HOST-A | option CHK with `price: null`, then `price: 50` | Stored `Price` NULL then 50.00; detail `price` 60 then 50 |
| `AOG-02-D09` | Concurrency | `TOKEN_A_ADMIN` · HOST-A | stale / missing `updatedAt`; two creates with the same name at once | Stale message; one created, the other "already exists" |
| `AOG-02-D10` | Error hygiene | `TOKEN_A_ADMIN` · HOST-A | `groupId: "abc"`; malformed `options` | Field or generic message; no SQL text |
| `AOG-02-D11` | Data (D11) | `TOKEN_A_ADMIN` · HOST-A | option `{ optionType: "AddOn", sizeId: null, stockItemId: CHEESE, price: 30 }`; option with PANEER's Menu size, `price: 180`; the same without price | New `SaleItemSize` for CHEESE (`Regular`, `AddOn`, `AddOnPrice = 30`, line CHEESE 1); PANEER size `SaleType = 'Both'`, `AddOnPrice = 180`; option `Price` NULL; without price: `NeedPrice`, nothing written |
| `AOG-02-D12` | Business-rule bypass | `TOKEN_A_ADMIN` · HOST-A | `stockItemId` of a batch recipe; of an item that already has sizes; of CO-B | "One or more add-on items are not available"; nothing written |

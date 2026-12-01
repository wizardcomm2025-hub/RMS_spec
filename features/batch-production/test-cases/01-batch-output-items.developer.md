# 01 — Manage prepared items — developer test cases

- Use case: [`../01-batch-output-items.md`](../01-batch-output-items.md)
- API: [`../api-contract.md`](../api-contract.md) · response shapes: [`project-overview.md` → API conventions](../../../project-overview.md#api-conventions)
- Data model: [`../data-model.md`](../data-model.md)
- Fixtures and tokens: [`README.md`](./README.md#test-data)

## Test cases

| ID | Category | Caller (token · Origin) | Request (what is manipulated) | Expected result |
|---|---|---|---|---|
| `BAT-01-D01` | Authentication | no token / expired / tampered · HOST-A | each Prepared Item endpoint | 401; nothing written |
| `BAT-01-D02` | SuperAdmin boundary | `TOKEN_SA` · HOST-A | `GetBatchOutputList`, `AddEditBatchOutput` | 401; nothing written |
| `BAT-01-D03` | Permission | `TOKEN_U_STAFF` · HOST-A | list, detail, add, edit, status, delete | `status: false`, "You don't have permission to perform this action."; nothing written |
| `BAT-01-D04` | Company isolation | `TOKEN_A_ADMIN` · HOST-A | detail / edit / status / delete with `stockItemId` = OB | "Item not found"; OB unchanged |
| `BAT-01-D05` | Company isolation | `TOKEN_A_ADMIN` · HOST-B | `GetBatchOutputList` | 401 or empty per Origin rule; no CO-A or CO-B rows mixed |
| `BAT-01-D06` | Input validation | `TOKEN_A_ADMIN` · HOST-A | add with empty name; 101-char name; conversion 0 with an alternate unit; CO-B location id | Field messages / "One or more locations are not available"; nothing written. No locations at all is accepted (D15) |
| `BAT-01-D07` | Business-rule bypass | `TOKEN_A_ADMIN` · HOST-A | `ChangeBatchOutputStatus` B-RICE off; `DeleteBatchOutput` B-RICE | D10 message; "This item is in use and can't be deleted. Deactivate it instead."; unchanged |
| `BAT-01-D08` | Business-rule bypass | `TOKEN_A_ADMIN` · HOST-A | edit B-CHICKEN after a production with a new `uom` | "The unit can't change because this item is already in use."; unit unchanged |
| `BAT-01-D09` | Over-posting | `TOKEN_A_ADMIN` · HOST-A | add with `companyId: CO-B`, `isBatchOutput: false`, `classificationId: 2`, `salesPrice: 99`, `isActive: false` | Saved for CO-A with `IsBatchOutput = 1`, `ClassificationId = 1`, no price, active |
| `BAT-01-D10` | Concurrency | `TOKEN_A_ADMIN` · HOST-A | edit with a stale `updatedAt` | "This item was changed by someone else. Reload and try again."; unchanged |
| `BAT-01-D11` | Injection / encoding | `TOKEN_A_ADMIN` · HOST-A | name `Rice'; DROP TABLE StockItem;--`; search `%_[` | Refused by the character set / searched literally; no SQL error |
| `BAT-01-D12` | Error hygiene | `TOKEN_A_ADMIN` · HOST-A | `pageSize: -1`, `stockItemId: "abc"` | Field message or "Something went wrong. Please try again."; no stack trace or SQL text |
| `BAT-01-D13` | Data | `TOKEN_A_ADMIN` · HOST-A | add "Biryani egg" at CK and O1 | One `StockItem` (`IsBatchOutput = 1`), two `ItemWarehouseMap`, two zero `Stock`, two zero `StockCheck` rows |

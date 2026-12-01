# 04 — See which add-on groups a sale item offers — developer test cases

- Use case: [`../04-groups-on-sale-items.md`](../04-groups-on-sale-items.md)
- API: [`../api-contract.md`](../api-contract.md) · response shapes: [`project-overview.md` → API conventions](../../../project-overview.md#api-conventions)
- Fixtures and tokens: [`README.md`](./README.md#test-data)

## Test cases

| ID | Category | Caller (token · Origin) | Request | Expected result |
|---|---|---|---|---|
| `AOG-04-D01` | Data | `TOKEN_A_ADMIN` · HOST-A | `GetSaleItemDetail` BATCH | `addOnGroups: ["Biryani extras"]` |
| `AOG-04-D02` | Data | `TOKEN_A_ADMIN` · HOST-A | after delete | `addOnGroups: []` |
| `AOG-04-D03` | Company isolation | `TOKEN_A_ADMIN` · HOST-A | an item of CO-B | "Item not found" |

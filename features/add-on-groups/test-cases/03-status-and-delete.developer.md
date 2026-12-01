# 03 — Switch an add-on group on or off, or delete it — developer test cases

- Use case: [`../03-status-and-delete.md`](../03-status-and-delete.md)
- API: [`../api-contract.md`](../api-contract.md) · response shapes: [`project-overview.md` → API conventions](../../../project-overview.md#api-conventions)
- Fixtures and tokens: [`README.md`](./README.md#test-data)

## Test cases

| ID | Category | Caller (token · Origin) | Request | Expected result |
|---|---|---|---|---|
| `AOG-03-D01` | Authentication | none / `TOKEN_SA` · HOST-A | both endpoints | 401 |
| `AOG-03-D02` | Permission | `TOKEN_U_VIEW` · HOST-A | both | Permission message; unchanged |
| `AOG-03-D03` | Company isolation | `TOKEN_A_ADMIN` · HOST-A | CO-B `groupId` | "Add-on group not found" |
| `AOG-03-D04` | Business rule | `TOKEN_A_ADMIN` · HOST-A | switch on a group whose item already has 10 active groups | "{item} already has 10 add-on groups" |
| `AOG-03-D05` | Deleted | `TOKEN_A_ADMIN` · HOST-A | status / delete / save on a deleted group | "Add-on group not found" |
| `AOG-03-D06` | Concurrency | `TOKEN_A_ADMIN` · HOST-A | stale `updatedAt` | Stale message; unchanged |

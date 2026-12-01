# 01 — See add-on groups — developer test cases

- Use case: [`../01-view-add-on-groups.md`](../01-view-add-on-groups.md)
- API: [`../api-contract.md`](../api-contract.md) · response shapes: [`project-overview.md` → API conventions](../../../project-overview.md#api-conventions)
- Fixtures and tokens: [`README.md`](./README.md#test-data)

## Test cases

| ID | Category | Caller (token · Origin) | Request | Expected result |
|---|---|---|---|---|
| `AOG-01-D01` | Authentication | none / expired / tampered / `TOKEN_SA` · HOST-A | `GetAddOnGroupList` | 401 |
| `AOG-01-D02` | Permission | `TOKEN_U_STAFF` · HOST-A | `GetAddOnGroupList` | "You don't have permission to perform this action." |
| `AOG-01-D03` | Company isolation | `TOKEN_A_ADMIN` · HOST-A | search a CO-B group name; `stockItemId` of a CO-B item | No rows |
| `AOG-01-D04` | Data | `TOKEN_A_ADMIN` · HOST-A | default | Biryani extras `optionCount: 3, minSelect: 0, maxSelect: 3, itemCount: 1, attentionCount: 0`; no deleted groups |
| `AOG-01-D05` | Export | `TOKEN_A_ADMIN` · HOST-A | `export: true` | One row per option, not paged |
| `AOG-01-D06` | Input validation | `TOKEN_A_ADMIN` · HOST-A | `pageSize: 0 / 10000`, `status: "X"`, `search` with `%`, `_`, `[` and a quote | Page size clamped; unknown status ignored; search literal; no SQL text |

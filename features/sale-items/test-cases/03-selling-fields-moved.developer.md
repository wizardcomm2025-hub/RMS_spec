# 03 — Selling fields leave the Recipe and Prepared Item dialogs — developer test cases

- Use case: [`../03-selling-fields-moved.md`](../03-selling-fields-moved.md)
- API: [`../api-contract.md`](../api-contract.md)
- Fixtures and tokens: [`README.md`](./README.md#test-data)

## Test cases

| ID | Category | Caller | Request | Expected result |
|---|---|---|---|---|
| `SAL-03-D01` | Keep selling (D6) | `TOKEN_A_ADMIN` · HOST-A | `AddEditRecipeItem` edit of FULL with `keepSelling: true`, `salesPrice: 1`, `menuSectionId: 0` | Saved; `SalesPrice` 150, `MenuSectionId` unchanged |
| `SAL-03-D02` | Compatibility | `TOKEN_A_ADMIN` · HOST-A | same without `keepSelling`, `salesPrice: 160` | `SalesPrice` 160 (old behaviour) |
| `SAL-03-D03` | New recipe | `TOKEN_A_ADMIN` · HOST-A | new Finished recipe, `keepSelling: true` | Saved with `SalesPrice` NULL, `MenuSectionId` NULL |
| `SAL-03-D04` | Prepared item | `TOKEN_A_ADMIN` · HOST-A | `AddEditBatchOutput` edit of B-CHICKEN with `keepSelling: true`, `salesPrice: null` | Price stays ₹70 |

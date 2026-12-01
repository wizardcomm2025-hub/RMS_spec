# 06 — Move existing prices into a "Regular" size — tester test cases

- Use case: [`../06-move-prices-to-sizes.md`](../06-move-prices-to-sizes.md)
- Screen design: [`../ui-ux.md`](../ui-ux.md)
- Fixtures: [`README.md`](./README.md#test-data)

## Test cases

| ID | Covers | Precondition | Steps | Expected result |
|---|---|---|---|---|
| `SAL-06-T01` | AC 1 | LEGACY with `SalesPrice` 120, no sizes | Run `TENANT_sizes_migrate.sql`; open Sale Items; find LEGACY. | ₹120.00, food cost as before, On POS; Edit shows one size Regular, "Uses 1 Plate of {LEGACY}". |
| `SAL-06-T02` | AC 3 | T01 | Run the script again; open Sale Items. | Nothing changes; LEGACY still one size. |

# 04 — See which add-on groups a sale item offers — tester test cases

- Use case: [`../04-groups-on-sale-items.md`](../04-groups-on-sale-items.md)
- Screen design: [`../ui-ux.md`](../ui-ux.md)
- Fixtures: [`README.md`](./README.md#test-data)

## Test cases

| ID | Covers | Precondition | Steps | Expected result |
|---|---|---|---|---|
| `AOG-04-T01` | AC 1 | AOG-02-T01 | Sale Items → Edit Chicken Dum Biryani batch. | "Add-on groups: Biryani extras — edit in Add-on Groups". |
| `AOG-04-T02` | AC 2 | Biryani extras switched off | Edit the batch again. | "Biryani extras (off)". |
| `AOG-04-T03` | AC 3 | T01 | Click **Add-on Groups**. | Add-on Groups opens filtered to Offered on = Chicken Dum Biryani batch. |
| `AOG-04-T04` | No groups | — | Edit PANEER (no group). | "No add-on groups — offer extras in Add-on Groups". |

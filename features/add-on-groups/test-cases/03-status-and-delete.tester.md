# 03 — Switch an add-on group on or off, or delete it — tester test cases

- Use case: [`../03-status-and-delete.md`](../03-status-and-delete.md)
- Screen design: [`../ui-ux.md`](../ui-ux.md)
- Fixtures: [`README.md`](./README.md#test-data)

## Test cases

| ID | Covers | Precondition | Steps | Expected result |
|---|---|---|---|---|
| `AOG-03-T01` | Main flow 1, AC 1 | Biryani extras on 1 item | Switch off; confirm. | "Switch off Biryani extras? It stays attached to 1 items but won't be offered."; **Add-on group switched off**; Inactive. |
| `AOG-03-T02` | Main flow 2 | T01 | Switch on. | No confirm; **Add-on group switched on**. |
| `AOG-03-T03` | AC 2 | — | Delete Mutton extras; confirm; create a new "Mutton extras". | "Delete Mutton extras? It is removed from 2 items. This can't be undone."; **Add-on group deleted**; new group saves. |
| `AOG-03-T04` | Permissions | — | U-VIEW. | No switch, no Delete. |

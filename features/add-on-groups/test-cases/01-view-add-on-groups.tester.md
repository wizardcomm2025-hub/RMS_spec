# 01 — See add-on groups — tester test cases

- Use case: [`../01-view-add-on-groups.md`](../01-view-add-on-groups.md)
- Screen design: [`../ui-ux.md`](../ui-ux.md)
- Fixtures: [`README.md`](./README.md#test-data)

## Test cases

| ID | Covers | Precondition | Steps | Expected result |
|---|---|---|---|---|
| `AOG-01-T01` | AC 1 | "Biryani extras" saved (02-T01) | A-ADMIN: open **POS Configuration → Add-on Groups**. | Row: Biryani extras · "3 options" · "Up to 3 · optional" · "Chicken piece ₹60 · Aloo ₹20 · Boiled egg ₹12" · "1 item" · Active. |
| `AOG-01-T02` | AC 2 | T01 | In Sale Items, change ALOO to Menu item; reload Add-on Groups. | Chip "1 option needs attention" under Biryani extras; tooltip names Aloo. |
| `AOG-01-T03` | AC 3 | T01 | Search "egg"; then Offered on = Chicken Dum Biryani batch; Clear filters. | Only groups with Egg; then only its groups; then all. |
| `AOG-01-T04` | AC 5 | T01 | Export CSV. | `add-on-groups-<today>.csv`, one line per option, amounts with 2 decimals. |
| `AOG-01-T05` | Empty state | No groups | Open the screen. | "No add-on groups yet. Create one to offer extras like extra chicken or a spice level." with **＋ Add add-on group**. |
| `AOG-01-T06` | Permissions | — | U-STAFF; then U-VIEW. | U-STAFF: menu hidden, no-permission page. U-VIEW: list without Add, Edit, switch or Delete. |
| `AOG-01-T07` | AC 6 | T01 | Open at 360 px. | Cards; no sideways scroll. |

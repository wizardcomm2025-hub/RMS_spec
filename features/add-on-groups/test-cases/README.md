# Test cases — Add-on Groups

Feature code `AOG`.

## Test data

| Name | What |
|---|---|
| CO-A, CO-B | Two companies (HOST-A, HOST-B) |
| BATCH | CO-A batch recipe "Chicken Dum Biryani batch" with sizes Full plate ₹150, Half plate ₹90 (Sale Items) |
| VEG | CO-A Finished recipe "Veg Biryani", one size ₹120 |
| CHK | CO-A prepared item "Chicken piece", one size Menu + add-on ₹70 / add-on ₹60, food cost ₹17.11 |
| ALOO | CO-A prepared item "Aloo", one size Add-on only, add-on ₹20, food cost ₹5.13 |
| EGG | CO-A Semi-Finished "Boiled egg", one size Add-on only, add-on ₹15, food cost ₹6.21 |
| PANEER | CO-A Finished recipe "Paneer Tikka", one size Menu item ₹220 (not an add-on) |
| CHEESE | CO-A raw material "Cheese slice", unit Pcs, last purchase ₹12, not on the POS |
| B-CHK | CO-B size sold as add-on |
| A-ADMIN | all permissions (`TOKEN_A_ADMIN`) |
| U-VIEW | `viewlist_add_on_group` and `viewlist_sale_item` only (`TOKEN_U_VIEW`) |
| U-STAFF | no add-on group permissions (`TOKEN_U_STAFF`) |
| `TOKEN_SA` | SuperAdmin token |

## Files

| Use case | Tester | Developer |
|---|---|---|
| 01 | [`01-view-add-on-groups.tester.md`](./01-view-add-on-groups.tester.md) | [`01-view-add-on-groups.developer.md`](./01-view-add-on-groups.developer.md) |
| 02 | [`02-save-add-on-group.tester.md`](./02-save-add-on-group.tester.md) | [`02-save-add-on-group.developer.md`](./02-save-add-on-group.developer.md) |
| 03 | [`03-status-and-delete.tester.md`](./03-status-and-delete.tester.md) | [`03-status-and-delete.developer.md`](./03-status-and-delete.developer.md) |
| 04 | [`04-groups-on-sale-items.tester.md`](./04-groups-on-sale-items.tester.md) | [`04-groups-on-sale-items.developer.md`](./04-groups-on-sale-items.developer.md) |

## Endpoint checklist

Every endpoint is covered for Authentication, Company isolation, SuperAdmin boundary, Permission, Input validation, Over-posting and Error hygiene. Concurrency applies to save, status and delete (edit token); Business-rule bypass to `SaveAddOnGroup` (non-add-on sizes, item limit).

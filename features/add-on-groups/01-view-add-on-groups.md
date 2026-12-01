# 01 — See add-on groups

## Summary

A manager opens **POS Configuration → Add-on Groups** and sees every group: its name, what the customer picks (rule), its options with prices, how many items offer it, and whether it is on. Problems stand out: options that are no longer add-ons and groups attached to nothing. The list can be searched, filtered and exported.

## Prerequisites

- **Backend.** `GetAddOnGroupList` (see [`api-contract.md`](./api-contract.md)).
- **Data.** `AddOnGroup`, `AddOnGroupOption`, `AddOnGroupItem`; `Sp_GetAddOnGroups` (see [`data-model.md`](./data-model.md)).
- **Central.** Menu `pos_configurations.add_on_group` and permissions (D8).
- **Depends on.** Sale Items built.

## Actors & preconditions

A company user with `viewlist_add_on_group`.

## Main flow

1. **What is listed.** Groups of the company that aren't deleted, 25 per page, sorted by name, with a total.
2. **Columns.**
   - **Group:** the name, with caption "4 options".
   - **Customer picks:** "Up to 3 · optional", "Exactly 1 · required", "1 to 2 · required" or "Any · optional".
   - **Options:** the first three as "Chicken piece ₹60 · Aloo ₹20 · Egg ₹15 +1 more".
   - **Offered on:** "2 items", with a tooltip listing them, or "Not offered yet" in warning colour.
   - **Status:** Active / Inactive.
   - **Actions:** Edit, the status switch, Delete.
3. **Warning.** A group with options that are no longer add-ons (D5) shows a warning chip "1 option needs attention" under its name.
4. **Filters (on the server).**
   - Search matches the group name, option names and item names.
   - Status: Active / Inactive / All.
   - Offered on: one sale item.
5. **Header buttons:** **＋ Add add-on group** ([02](./02-save-add-on-group.md)) and **Export CSV** (D10).

## Alternative flows

- **No groups yet.** "No add-on groups yet. Create one to offer extras like extra chicken or a spice level." with **＋ Add add-on group**.
- **No match.** "No add-on groups match these filters." with Clear filters.
- **Load error.** "We couldn't load your add-on groups. Check your connection and try again." with Retry.
- **No permission.** The menu is hidden and the page shows the no-permission state.

## Acceptance criteria

1. "Biryani extras" (Chicken piece ₹60, Aloo ₹20, Egg ₹15; up to 3; on Chicken Dum Biryani) shows "3 options", "Up to 3 · optional", the three options with prices, "1 item", Active.
2. An option whose size was changed to *Menu item* in Sale Items shows the warning chip on its group.
3. Searching "egg" finds groups that contain Egg. Filtering Offered on = Chicken Dum Biryani shows only its groups.
4. Deleted groups never appear. Another company's groups never appear.
5. The CSV has one line per option of every filtered group.
6. The screen follows `UI_UX_STANDARDS.md` §12 at 360–1920 px with all feedback states.

## Platform notes

### RMS API
`POST /Setting/GetAddOnGroupList` (`viewlist_add_on_group`), `[CompanyAuthorize]`.

### Data — Tenant DB
`AddOnGroup`, `AddOnGroupOption`, `AddOnGroupItem`, `SaleItemSize`, `StockItem`.

### Data — Central DB
Menu row and plan rows (D8).

### Integrations
Not touched.

### Admin dashboard
Route `/admin/add-on-group`. Layout in [`ui-ux.md`](./ui-ux.md) §1.

## Configuration
None.

## Out of scope
- How often each add-on is sold (needs POS data, later phase).

## Open questions
None.

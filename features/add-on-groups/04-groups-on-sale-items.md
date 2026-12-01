# 04 — See which add-on groups a sale item offers

## Summary

On **Sale Items**, the Edit dialog shows which add-on groups the item offers, read-only, with a link to Add-on Groups. Groups have one home (the Add-on Groups screen). The Sale Items dialog only shows where the item stands, as the Recipe dialog does for prices.

## Prerequisites

- **Backend.** `GetSaleItemDetail` returns the item's groups.
- **Data.** `Sp_GetSaleItemDetail` changed (adds `AddOnGroups`).
- **Depends on.** [02](./02-save-add-on-group.md); Sale Items use case 02.

## Actors & preconditions

A company user with `viewlist_sale_item`.

## Main flow

1. In the Sale Items Edit dialog, under the sizes table, a line reads:
   "Add-on groups: **Biryani extras**, **Spice level** — edit in **Add-on Groups**".
   An inactive group shows "(off)" after its name.
2. With no groups it reads: "No add-on groups — offer extras in **Add-on Groups**".
3. The link opens `/pos_configurations/add_on_group` with the Offered on filter set to this item.

## Alternative flows

- **User without `viewlist_add_on_group`.** The line shows the names but no link.

## Acceptance criteria

1. Chicken Dum Biryani shows "Biryani extras" after the worked example of [02](./02-save-add-on-group.md).
2. Deleted groups never show; switched-off groups show "(off)".
3. Following the link lists only the groups offered on that item.

## Platform notes

### RMS API
`GetSaleItemDetail` + `addOnGroups` (comma-separated names, "(off)" marked).

### Data — Tenant DB
`Sp_GetSaleItemDetail` reads `AddOnGroupItem` and `AddOnGroup`.

### Data — Central DB
Not touched.

### Integrations
Not touched.

### Admin dashboard
Sale Items dialog (`sale-item-modal.tsx`); Add-on Groups page reads `?item=<id>`.

## Configuration
None.

## Out of scope
- Attaching groups from the Sale Items dialog (one home: Add-on Groups).

## Open questions
None.

# 03 — Switch an add-on group on or off, or delete it

## Summary

A manager switches a group off for a while, e.g. "Mutton extras" when mutton is out of season, without losing its options or the items it is attached to, and switches it back on later. A group that is no longer wanted is deleted: it leaves the list and its name can be used again.

## Prerequisites

- **Backend.** `ChangeAddOnGroupStatus`, `DeleteAddOnGroup` (see [`api-contract.md`](./api-contract.md)).
- **Data.** `Sp_ChangeAddOnGroupStatus`, `Sp_DeleteAddOnGroup`.
- **Depends on.** [01](./01-view-add-on-groups.md).

## Actors & preconditions

A company user with `edit_add_on_group` (status) or `delete_add_on_group` (delete).

## Main flow

1. **Switch off.** The row's status switch asks "Switch off Mutton extras? It stays attached to 2 items but won't be offered." On confirm the server sets `IsActive = 0`. Message "Add-on group switched off".
2. **Switch on.** No confirmation. Message "Add-on group switched on".
   - If an item already has 10 active groups, the switch is refused with "Chicken Dum Biryani already has 10 add-on groups".
3. **Delete.** The row's Delete asks "Delete Mutton extras? It is removed from 2 items. This can't be undone." On confirm the server sets `IsDeleted = 1` and `IsActive = 0` and switches off its item links. Message "Add-on group deleted".

## Alternative flows

- **Not found / other company / already deleted.** "Add-on group not found".
- **Stale.** "This group was changed by someone else. Reload and try again."
- **No permission.** Switch and Delete hidden; the API returns the permission message.

## Acceptance criteria

1. Switching off keeps options and items; Sale Items still lists the group on the item with "(off)".
2. Deleting frees the name: a new "Mutton extras" can be created.
3. A deleted group can't be switched on, edited or deleted again.
4. Another company's group id is refused.

## Platform notes

### RMS API
`POST /Setting/ChangeAddOnGroupStatus` (`edit_add_on_group`), `POST /Setting/DeleteAddOnGroup` (`delete_add_on_group`).

### Data — Tenant DB
`AddOnGroup`, `AddOnGroupItem`.

### Data — Central DB
Not touched.

### Integrations
Not touched.

### Admin dashboard
Row actions on `/admin/add-on-group`.

## Configuration
None.

## Out of scope
- Restoring a deleted group.

## Open questions
None.

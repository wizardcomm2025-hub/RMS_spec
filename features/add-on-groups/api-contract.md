# API contract — Add-on Groups

All `POST`, `{ Status, Message, Data }`, company and user from the token, `[CompanyAuthorize]`. 401 for no / invalid / SuperAdmin token. Refusals: HTTP 200, `status: false`, the message from the use case.

## New endpoints

| Endpoint | Permission | Request → Data |
|---|---|---|
| `/Setting/GetAddOnGroupList` | `viewlist_add_on_group` | `{ pageNumber, pageSize, search, status ("Active" / "Inactive"), stockItemId, export }` → rows `{ groupId, groupName, minSelect, maxSelect, isActive, optionCount, optionPreview ("Chicken piece\|60\|\|Aloo\|20…"), itemCount, itemNames, attentionCount, updatedAt, totalCount }`. With `export: true`: the same row shape, one row per option, with `optionName, optionType, price, foodCost, margin` filled (preview fields empty). |
| `/Setting/GetAddOnGroupDetail` | `viewlist_add_on_group` | `{ groupId }` → `{ groupId, groupName, minSelect, maxSelect, isActive, updatedAt, options: [{ optionId, optionType ("AddOn" / "Choice"), sizeId, itemName, sizeName, choiceName, overridePrice, addOnPrice, price, foodCost, margin, needsAttention }], items: [{ stockItemId, stockItemName }] }` |
| `/Setting/GetAddOnCandidates` | `create_add_on_group` or `edit_add_on_group` | `{ search }` → `[{ source ("Ready" / "New"), sizeId (null for an item with no sizes), stockItemId, itemName, sizeName, kind, uom, addOnPrice, foodCost }]`. |
| `/Setting/SaveAddOnGroup` | `create_add_on_group` (groupId 0) / `edit_add_on_group` | `{ groupId, groupName, minSelect, maxSelect, updatedAt, options: [{ optionId (0 = new), optionType, sizeId, stockItemId (an item with no sizes, D11), choiceName, price }], items: [stockItemId] }` (option order = sort order) → `{ response, groupId, updatedAt, extra }`, "Add-on group saved". |
| `/Setting/ChangeAddOnGroupStatus` | `edit_add_on_group` | `{ groupId, isActive, updatedAt }` → "Add-on group switched on" / "Add-on group switched off". |
| `/Setting/DeleteAddOnGroup` | `delete_add_on_group` | `{ groupId, updatedAt }` → "Add-on group deleted". |

## Changed endpoints

| Endpoint | Change |
|---|---|
| `/Setting/GetSaleItemDetail` | + `addOnGroups: string[]` (use case 04; " (off)" marks inactive groups). |

## Messages

**Name**
- `Enter a group name`
- `Use up to 60 characters`
- `{name} already exists`

**Rule**
- `Enter a number from 0 to 20`
- `Minimum can't be more than maximum`
- `Maximum can't be more than the number of options ({n})`
- `A required group needs at least 1 option`

**Options**
- `Add at least one option`
- `A group can have at most 30 options`
- `One or more add-on items are not available`
- `{item} is listed twice`
- `Remove options that are no longer add-ons: {names}`
- `Enter a price for {item} — it becomes its add-on price`
- `Enter a choice name`
- `{choice} is listed twice`
- `Enter a price of 0 or more`

**Items**
- `One or more items are not available`
- `A group can be offered on at most 200 items`
- `{item} already has 10 add-on groups`

**Group and access**
- `Add-on group not found`
- `This group was changed by someone else. Reload and try again.`
- `You don't have permission to perform this action.`
- `Something went wrong. Please try again.`

**Success**
- `Add-on group saved`
- `Add-on group switched on`
- `Add-on group switched off`
- `Add-on group deleted`

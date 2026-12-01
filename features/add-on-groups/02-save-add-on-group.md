# 02 — Add or edit an add-on group

## Summary

A manager creates "Biryani extras":
- **Name and rule:** the group name, and how many extras the customer may pick (0 to 3).
- **Options:** the extras, which are add-on items from Sale Items (chicken piece, aloo, egg) and plain choices with no stock.
- **Prices:** each option's price, with the option's food cost and margin shown alongside.
- **Offered on:** which dishes offer the group (Chicken Dum Biryani, Veg Biryani).

The same dialog edits an existing group.

## Prerequisites

- **Backend.** `GetAddOnGroupDetail`, `GetAddOnCandidates`, `SaveAddOnGroup`; Sale Items' `GetSaleItemList` for the Offered on picker (see [`api-contract.md`](./api-contract.md)).
- **Data.** `Sp_GetAddOnGroupDetail`, `Sp_GetAddOnCandidates`, `Sp_SaveAddOnGroup`.
- **Depends on.** [01](./01-view-add-on-groups.md); Sale Items (sizes sold as add-ons).

## Actors & preconditions

A company user with `create_add_on_group` (new) or `edit_add_on_group` (edit).

## Main flow

1. **＋ Add add-on group** opens "New add-on group"; **Edit** opens "Edit add-on group — Biryani extras". See [`ui-ux.md`](./ui-ux.md) §2.
2. **Group name** (required).
3. **Customer picks:** a choice of four presets, which fill Min and Max:

   | Preset | Min | Max |
   |---|---|---|
   | Optional, any number | 0 | — |
   | Optional, up to N | 0 | N |
   | Required, exactly 1 | 1 | 1 |
   | Custom | set | set |

   A plain sentence repeats the rule, e.g. "Customer may pick up to 3 options, or none."
4. **Options table.** Columns: Option, Type, Price, Food cost, Margin, 🗑.
   - **＋ Add add-on item** adds a row with a picker (`GetAddOnCandidates`) in two groups (D11):
     - **Ready add-ons**, e.g. "Chicken piece · Prepared item · ₹60". The price shows the add-on price as a placeholder ("From Sale Items"); typing a price overrides it (Q4).
     - **Not on the POS yet**, e.g. "Cheese slice · Raw material · Pcs" or "Raita · Semi-Finished · L". The price is required; its helper reads "Becomes an add-on in Sale Items". On save the item is added to Sale Items as an add-on at that price.
   - **＋ Add choice** adds a row with a name field ("Mild") and a price (default 0). There is no food cost.
   - Options can be reordered by drag handle or ↑ ↓. This is the order the POS will show.
5. **Offered on:** a multi-select of sale items (search by name), shown as chips. It may be empty (D4).
6. **Save.**
   - The server checks: permission, edit token, name (D2), rule (D2), options (D3), items (D4).
   - Then it saves the group, its options and its items.
   - Message "Add-on group saved". The list refreshes.

## Worked example — Biryani extras

| Option | Type | Price | Food cost | Margin |
|---|---|---|---|---|
| Chicken piece | Add-on item | ₹60 (from Sale Items) | ₹17.11 | ₹42.89 |
| Aloo | Add-on item | ₹20 (from Sale Items) | ₹5.13 | ₹14.87 |
| Boiled egg | Add-on item | ₹12 (override; Sale Items says ₹15) | ₹6.21 | ₹5.79 |

Rule: Optional, up to 3. Offered on: Chicken Dum Biryani.

## Alternative flows

- **Name.** "Enter a group name" · "Use up to 60 characters" · "Biryani extras already exists".
- **Rule.**
  - "Minimum can't be more than maximum"
  - "Maximum can't be more than the number of options (3)"
  - "A required group needs at least 1 option"
  - "Enter a number from 0 to 20"
- **Options.**
  - "Add at least one option"
  - "A group can have at most 30 options"
  - "Chicken piece is listed twice"
  - "Enter a choice name"
  - "Mild is listed twice"
  - "Enter a price of 0 or more"
- **Stale add-on (D5).** "Remove options that are no longer add-ons: Egg (Regular)".
- **No price for a new add-on (D11).** "Enter a price for Cheese slice — it becomes its add-on price".
- **Items.**
  - "One or more items are not available" (not a sale item, inactive, another company)
  - "Chicken Dum Biryani already has 10 add-on groups"
- **Not found / stale token.** "Add-on group not found" · "This group was changed by someone else. Reload and try again."
- **No permission.** "You don't have permission to perform this action."
- **Close with changes.** "Discard changes?"

## Acceptance criteria

1. The worked example saves. The list shows "3 options", "Up to 3 · optional", "1 item".
2. **Price override.** With the egg override blank, the egg price follows Sale Items: after its add-on price changes to ₹18, the group shows ₹18. With the override set, it stays at ₹12.
3. **Choices.** A required "Spice level" with choices Mild / Medium / Hot at ₹0 saves as "Exactly 1 · required".
4. **Item picker.** It never offers sizes sold as *Menu item*, inactive sizes, or another company's sizes. A direct API call with one is refused.
5. **Edit and removed options.** Editing keeps option ids for options that stay. A removed option is switched off (`IsActive = 0`).
6. **Refusals.** A stale token, another company's group, item or size, or over-posted fields (company, food cost) are refused or ignored.
7. **New add-on (D11).** Picking "Cheese slice" (raw, not on the POS) with price ₹30 and saving:
   - adds Cheese slice to Sale Items with one size Regular, Add-on only, add-on ₹30, using 1 Pcs;
   - links the group option to that size;
   - lists Cheese slice under Ready add-ons next time.

   Picking a Menu item size (Paneer Tikka ₹220) with ₹180 switches it to Menu + add-on (add-on ₹180).
8. **Phone layout.** At 360 px the options become cards. Offered on chips wrap. There is no sideways scroll.

## Platform notes

### RMS API
`GetAddOnGroupDetail` (`viewlist_add_on_group`), `GetAddOnCandidates` (`create_add_on_group` or `edit_add_on_group`), `SaveAddOnGroup` (create or edit by id).

### Data — Tenant DB
`AddOnGroup`, `AddOnGroupOption`, `AddOnGroupItem`; reads `SaleItemSize`, `fn_SaleItemSizes`, `StockItem`.

### Data — Central DB
Not touched.

### Integrations
Not touched (Q1).

### Admin dashboard
Dialog on `/admin/add-on-group`.

## Configuration
None.

## Out of scope
- A different rule per item (the rule belongs to the group).
- Nested groups (an option opening another group).

## Open questions
None.

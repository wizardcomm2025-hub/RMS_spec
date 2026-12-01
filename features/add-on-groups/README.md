# Add-on Groups (phase 3 of add-ons)

An **add-on group** is a named set of extras the POS offers on a dish, with a rule for how many the customer may pick.

Examples:
- **"Biryani extras"**: Chicken piece ₹60, Aloo ₹20, Egg ₹15; pick up to 3, optional.
- **"Spice level"**: Mild, Medium, Hot; pick exactly 1, required.

Groups are set up on a new **POS Configuration → Add-on Groups** screen and attached to sale items, e.g. to Chicken Dum Biryani, so that all its sizes offer them. This phase only sets the groups up. How a POS reads them is decided later (Q1).

Status (2026-11-25): **Built — approved 2026-11-25; SQL not yet run; testing deferred.** Plan: [`RMS_API/specs/add-on-groups/plan.md`](../../../RMS_API/specs/add-on-groups/plan.md). Developer guide: [`developer-guide.html`](./developer-guide.html).

Feature code (used in test IDs): `AOG`

## Scope

- **New screen, POS Configuration → Add-on Groups.** It lists groups with their options, pick rule, the items they're offered on, and status. It also has search, filters and CSV export.
- **Add / Edit dialog.** It covers:
  - the group name and the pick rule (min / max);
  - options, which are either **add-on items** (sizes sold as *Add-on only* or *Menu + add-on* in Sale Items) or **plain choices** (no stock, e.g. "Mild", "No onion");
  - each option's price: an add-on item uses its add-on price unless the group overrides it, and a choice has its own price (often ₹0);
  - **Offered on**: the sale items the group is attached to.
- **Switch a group on or off, or delete it.**
- **Sale Items:** the dialog shows a read-only line "Add-on groups: Biryani extras, Spice level — edit in Add-on Groups".

## Out of scope

- How a POS reads groups. That covers the RMS order API menu endpoint, order and bill add-on lines, and the PosPro export; all are decided later (Q1).
- Stock deduction for add-ons sold (phase 4).
- Different groups per size (Q2: groups attach to the whole item).
- Time-based or channel-based groups (e.g. "Breakfast extras", "Swiggy only").

## Use cases

| # | File | Use case |
|---|---|---|
| 01 | [`01-view-add-on-groups.md`](./01-view-add-on-groups.md) | See add-on groups with their options, rule, items and status |
| 02 | [`02-save-add-on-group.md`](./02-save-add-on-group.md) | Add or edit a group: name, pick rule, options (add-on items and choices) with prices, and the items it is offered on |
| 03 | [`03-status-and-delete.md`](./03-status-and-delete.md) | Switch a group on or off; delete it |
| 04 | [`04-groups-on-sale-items.md`](./04-groups-on-sale-items.md) | Sale Items shows which groups an item offers |

## Key concepts

| Term | Meaning |
|---|---|
| **Add-on group** | A named set of options with a pick rule, attached to sale items. |
| **Add-on item option** | A sale item size sold as *Add-on only* or *Menu + add-on* (Sale Items). It has stock and food cost (its uses lines). |
| **Choice option** | A plain choice with no stock (Mild, Medium, Hot, "No onion"), with its own price (₹0 or more). |
| **Pick rule** | Min and max options the customer may pick. Min 0 = optional; min 1 = required. Max blank = no limit. |
| **Offered on** | The sale items the group is attached to; all their sizes offer it. |

## Decisions

| # | Decision | Date |
|---|---|---|
| Q1 | **Setup only for now.** This phase builds the screen and data. How a POS (the RMS order API or PosPro) reads groups, and order and bill add-on lines, come later. | 2026-11-25 |
| Q2 | **Groups attach to the whole sale item.** Every size of the item offers the group. | 2026-11-25 |
| Q3 | **Options are add-on items and plain choices.** Add-on items come from Sale Items (sizes sold as Add-on only or Menu + add-on). Choices have no stock. | 2026-11-25 |
| Q4 | **Price = the add-on price, with an optional override per group.** An empty override uses the size's add-on price as it is now, so later changes in Sale Items flow through. | 2026-11-25 |
| D1 | Tables `AddOnGroup`, `AddOnGroupOption`, `AddOnGroupItem` (**NEW**; see [`data-model.md`](./data-model.md)). | 2026-11-25 (default) |
| D2 | Group name 1–60 characters, unique per company among groups that aren't deleted. Pick rule: min 0–20; max blank (no limit) or 1–20; min ≤ max; max ≤ number of options; a required group (min ≥ 1) needs at least min options. | 2026-11-25 (default) |
| D3 | Options: 1–30 per group. An add-on item must be an active size of an active item of the company, sold as Add-on only or Menu + add-on, or an item / Menu item size made an add-on on save (D11). Each appears once per group. Choice names are 1–60 characters, unique within the group, price 0 – 99,999,999.99 with 2 decimals. An override price follows the same price rule. | 2026-11-25 (default) |
| D4 | Offered on: 0–200 sale items of the company (listed in Sale Items, D18 there). An item can be in at most 10 active groups. A group can be saved with no items (set up now, attach later). | 2026-11-25 (default) |
| D5 | **Stale options.** If a size used as an option is later switched off, its item is removed, or it is changed to *Menu item*, the option is kept but marked "No longer an add-on". The list counts such options as a warning, the dialog shows them in error colour, and saving asks to remove them ("Remove options that are no longer add-ons"). | 2026-11-25 (default) |
| D6 | Edit token = the group's `UpdatedAt`. Saving replaces the group's options (kept rows by `OptionId`, new ones inserted, removed ones switched off) and its item list. | 2026-11-25 (default) |
| D7 | Switching off hides a group (later, from the POS) but keeps it attached. Delete is soft (`IsDeleted = 1`): the group leaves the list and frees its name. Deleted groups never come back. | 2026-11-25 (default) |
| D8 | Permissions `viewlist_add_on_group`, `create_add_on_group`, `edit_add_on_group`, `delete_add_on_group`. Menu **POS Configuration → Add-on Groups** (`pos_configurations.add_on_group`, Url `/pos_configurations/add_on_group` → `/admin/add-on-group`), next to Sale Items. | 2026-11-25 (default) |
| D9 | Option figures: an add-on item shows its price, food cost (the size's uses × cost, as in Sale Items) and margin. A choice shows its price only (no food cost). | 2026-11-25 (default) |
| D11 | **Make an add-on from the picker** (2026-11-25, user feedback). The add-on item picker lists two groups.
<br>• **Ready add-ons:** sizes sold as Add-on only or Menu + add-on.
<br>• **Not on the POS yet:** raw and Semi-Finished items with no sizes; Finished recipes and prepared items with no sizes; and sizes sold as *Menu item* only. Batch recipes are never offered.
<br>Picking from the second group makes the price required ("Enter its add-on price"). On save, in the same transaction, the server either adds the item to Sale Items as a **Regular** size (Add-on only, add-on price = the entered price, uses 1 unit of itself as Sale Items D19), or switches the Menu item size to **Menu + add-on** with that add-on price. The option then follows Sale Items (no override). | 2026-11-25 |
| D10 | CSV export: one line per option of every group matching the filters (group, rule, option, type, price, food cost, margin, offered on count, status). File `add-on-groups-YYYY-MM-DD.csv`. | 2026-11-25 (default) |

## Data and API

- Data model: [`data-model.md`](./data-model.md)
- API contract: [`api-contract.md`](./api-contract.md)
- UI / UX: [`ui-ux.md`](./ui-ux.md)
- Test cases: [`test-cases/README.md`](./test-cases/README.md)
- Plan, tasks, results: `RMS_API/specs/add-on-groups/`
- Module explainer: `RMS_API/specs/MODULES.md`

## Depends on

Sale Items (sizes, sold as, add-on price, food cost; `SaleItemSize`), Menu and permissions (central `Meta_Menu`, tenant permission tables).

## Cross-cutting open questions

- How the POS reads groups (Q1). This is to be decided before phase 4 (stock deduction on bills).

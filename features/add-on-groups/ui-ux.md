# UI / UX — Add-on Groups

Follows `RMS_API/specs/UI_UX_STANDARDS.md` §12 (Setting → Location is the reference): theme tokens only, money in the company currency, badges centred, numbers and Actions right-aligned, `SearchableSelect` for pickers. Wording is for restaurant staff: "Customer picks", "Offered on", "Add-on item", "Choice".

## 1. List (`/admin/add-on-group`)

```
PageHeader  POS Configuration › Add-on Groups              [⟳] [⤓ Export CSV] [＋ Add add-on group]
            Extras the POS offers on dishes, and how many a customer may pick.   About ▸
Filter bar  [Search group, option or item]  [Status ▾]  [Offered on ▾ item]  Clear filters
┌ Card list ──────────────────────────────────────────────────────────────────────────────────────┐
│ Group                 Customer picks          Options                              Offered on   Status   ⋯ │
│ Biryani extras        Up to 3 · optional      Chicken piece ₹60 · Aloo ₹20 · Egg ₹12   1 item   Active  ✎ ⏻ 🗑 │
│   3 options                                                                                     │
│ Spice level           Exactly 1 · required    Mild ₹0 · Medium ₹0 · Hot ₹0            4 items   Active  ✎ ⏻ 🗑 │
│   3 options                                                                                     │
│ Mutton extras         Up to 2 · optional      Mutton piece ₹90 · Egg ₹15           Not offered yet Inactive ✎ ⏻ 🗑 │
│   2 options · ⚠ 1 option needs attention                                                        │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘
Footer  1–25 of 6 add-on groups                                               ‹ 1 › · 25 / page
```

- **About:** "Add-on groups are the extras a POS offers on a dish, like extra chicken on biryani or a spice level. Each group has options (add-on items from Sale Items, or plain choices like Mild / Hot) and a rule for how many the customer may pick. Attach a group to the dishes that offer it."
- **Customer picks** text:

  | Min | Max | Text |
  |---|---|---|
  | 0 | — | "Any · optional" |
  | 0 | N | "Up to N · optional" |
  | 1 | 1 | "Exactly 1 · required" |
  | m | n | "m to n · required" |
  | m | — | "At least m · required" |

- **Options:** the first three as "Name ₹price", then "+N more", with a tooltip for the full list. Choices show their price too ("Mild ₹0").
- **Offered on:** "N items" with a tooltip of names. With none: "Not offered yet" in warning colour.
- **Attention:** a warning chip "1 option needs attention" (D5); its tooltip names the options.
- **Status:** chip, centred.
- **Actions:**
  - Edit (`edit_add_on_group`);
  - status switch (`edit_add_on_group`), with a confirm before switching off;
  - Delete (`delete_add_on_group`), with a confirm.
- **States:**
  - skeleton while loading, and a refresh bar;
  - empty: icon, text and **＋ Add add-on group**;
  - no match, with Clear filters;
  - error, with Retry.
- **Phone (< 600 px):** one card per group. Name and status on top; the rule; the options preview; "Offered on N items"; actions.
- **Deep link:** `?item=<stockItemId>` presets the Offered on filter (from Sale Items, use case 04).

## 2. Add / Edit dialog

`maxWidth="lg"`, full screen on phones. Title "New add-on group" or "Edit add-on group — {name}", caption "Extras a customer can add to a dish, and how many they may pick". The layout has two columns: group settings on the left (320 px) and the options on the right, so everything fits without scrolling. Below 900 px it is one column.

```
┌ Settings ─────────────────────┐ ┌ Options (3)                              [＋ Add-on item] [＋ Choice] ┐
│ Group name *  [Biryani extras]│ │ Add-on items come from Sale Items; leave the price blank to use theirs.│
│   What staff see on the POS   │ │ OPTION                         PRICE         FOOD COST   MARGIN        │
│                               │ │ [Chicken piece ▾]              [₹      ]     ₹17.11      ₹42.89  ↑↓🗑  │
│ Customer picks                │ │  Add-on item · Batch output    From Sale Items 28.5% of price          │
│ ◉ Optional — any number       │ │ [Alu Fried ▾]                  [₹ 20   ]     No cost yet         ↑↓🗑  │
│ ○ Optional — up to a limit    │ │  Add-on item · Batch output    Sale Items: ₹500                         │
│ ○ Required — exactly 1        │ │ [Mild          ]               [₹ 0    ]     —                   ↑↓🗑  │
│ ○ Custom                      │ │  Choice · no stock                                                     │
│ ⓘ Customer may pick any       │ └────────────────────────────────────────────────────────────────────────┘
│   number of options, or none. │
│                               │
│ Offered on                    │
│ [Add a dish ▾]                │
│ (Chicken Dum Biryani ×)       │
└───────────────────────────────┘
3 options · Any · optional · offered on 1 item                                         Cancel  [Save]
```

- **Customer picks.** Collapsed by default to one row: "Customer picks" with the chosen rule (e.g. "Optional — any number") and **Change ▾**. Clicking it opens the cards; the row reopens by itself when the rule has a problem. Four selectable cards, each with a short example ("e.g. extras on biryani", "e.g. up to 3 extras", "e.g. spice level"). The number fields appear only inside the chosen card. New groups start as "Optional — any number".
- **Rule hint.** Below the cards an info line repeats the rule in a sentence. Bad numbers show there at once, in warning colour. Rule vs option count ("You have 1 option — add more, or lower the limit to 1") shows only on Save, so it doesn't nag while options are still being added.
- **Options table.** Columns: Option, Price, Food cost, Margin, actions. The type shows as the option's helper text ("Add-on item · Prepared item" / "Choice · no stock") instead of a column.
  - Food cost shows its % of the price underneath; the margin is in success colour, or error colour when negative.
  - An item with no cost (0) shows "No cost yet" with a tooltip, and no margin.
  - Price helper text: "From Sale Items", or "Sale Items: ₹x" when overridden.
  - ↑ ↓ appear only with 2+ options.
- **Add-on item picker (D11).** The list is grouped:
  - **Ready add-ons** (info heading and accent): caption "{Kind} · ₹add-on".
  - **Not on the POS yet** (grey heading): caption "{Kind} · {unit}", or "Menu item · ₹price" for a Menu-only size.

  Picking a "not yet" item makes the price required, with the helper "Becomes an add-on in Sale Items".
- **Empty options.** A dashed box with the two add buttons inside.
- **Footer summary.** A live line, e.g. "3 options · Up to 3 · optional · offered on 1 item", sits beside Cancel / Save.

| Field | Control | Rules |
|---|---|---|
| Group name | text, counter | Required, 1–60, unique. |
| Customer picks | 4 selectable cards (radio group); number fields inside the chosen card | "Up to" N: 1–20. Custom: min 0–20, max blank (= any) or 1–20, min ≤ max. A sentence below updates live. |
| Add-on item | `SearchableSelect` from `GetAddOnCandidates` | Label "{Item}{ · Size if not Regular}", caption "{Kind} · add-on ₹60". Items already in the group are left out. |
| Choice | text | Required, 1–60, unique in the group. |
| Price (add-on item) | number, currency prefix, placeholder = the add-on price | Blank = use Sale Items ("₹60 · from Sale Items" helper). Filled = override, with the helper "was ₹15". |
| Price (choice) | number, currency prefix | Required, default 0. |
| Food cost / Margin | read-only | Add-on items only (D9); margin uses the effective price. |
| Order | ↑ ↓ buttons on each row | The order the POS will show. (Built without drag-and-drop; the buttons work by keyboard too.) |
| Offered on | `SearchableSelect` of sale items plus removable chips | 0–200 items. The picker caption shows kind and price range. |

- **Options needing attention (D5)** show in error colour with "No longer an add-on in Sale Items". Save is refused until they are removed, and the message names them.
- **Rule vs options.** "Up to 5" with 3 options shows a warning under the rule: "Only 3 options — the customer can pick at most 3". Save is refused.
- **Empty states.** Empty options: "Add the extras customers can pick, e.g. extra chicken, or choices like Mild / Hot." Empty Offered on: "Not offered on any item yet — the group is saved but no dish shows it."
- **Footer and errors.** Cancel · **Save** (with a spinner). API errors show in an Alert at the top. Closing with changes asks "Discard changes?".
- **Phone.** Options become cards (option, type chip, price, cost · margin, 🗑, ↑ ↓). The presets stack.

## 3. Sale Items dialog (use case 04)

Under the sizes table: "Add-on groups: **Biryani extras**, **Spice level** — edit in **Add-on Groups**". The link goes to `/pos_configurations/add_on_group?item={id}`. With no groups: "No add-on groups — offer extras in **Add-on Groups**".

## 4. Accessibility

- The preset radios form a labelled radio group, and the number fields have labels.
- Drag handles have ↑ ↓ keyboard alternatives.
- Chips have remove buttons with the label "Remove {item}".
- Colour is never the only signal: warning chips have text.
- Focus returns to the row's Edit button after the dialog closes.

## 10-point checklist

| # | Item | Where |
|---|---|---|
| 1 | Page anatomy | §1 |
| 2 | Responsive 360–1920 px | §1, §2 |
| 3 | Loading, refresh, empty, no-match, error | §1, §2 |
| 4 | Dialog pattern and validation | §2 |
| 5 | Confirms / discard | §1, §2 |
| 6 | Permissions hide actions | §1 |
| 7 | Theme tokens only | all |
| 8 | Money in the company currency | §1, §2 |
| 9 | Accessibility | §4 |
| 10 | Exact on-screen text | use cases 01–04 |

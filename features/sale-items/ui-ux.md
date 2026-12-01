# UI / UX — Sale Items

Follows `RMS_API/specs/UI_UX_STANDARDS.md` §12 (Setting → Location is the reference): theme tokens only, money in the company currency, badges centred, numbers and Actions right-aligned, `SearchableSelect` for pickers. The idea on screen is one rule: **every item has one or more sizes** (Q8).

## 1. List (`/admin/sale-item`)

```
PageHeader  POS Configuration › Sale Items          [⟳] [⤓ Export CSV] [＋ Add sale item]
            Prices, sizes and food cost of everything the POS sells.   About ▸
Filter bar  [Search item or size]  [Menu section ▾]  [Sold as ▾]  [Status ▾]  [Kind ▾]  Clear filters
            Kind: Recipe · Batch · Batch output · Stock item · Sale-only
┌ Card list ───────────────────────────────────────────────────────────────────────────────────────────┐
│ Item                         Menu section  Sold as  Price              Add-on  Food cost  Food %  Margin  Status    ⋯ │
│ ▾ Chicken Dum Biryani batch  Main Course   —        ₹90.00 – ₹550.00   —       —          —       —       On POS   ✎ │
│   Batch · 3 sizes                                                                                                   │
│     Full plate                             Menu     ₹150.00            —       ₹64.04     42.7%   ₹85.96  On POS     │
│     Half plate                             Menu      ₹90.00            —       ₹31.48     35.0%   ₹58.52  On POS     │
│     Family pack                            Menu     ₹550.00            —      ₹256.16     46.6%  ₹293.84  On POS     │
│ Paneer Tikka                 Main Course   Menu     ₹220.00            —       ₹74.10     33.7%  ₹145.90  On POS   ✎ │
│   Recipe                                                                                                            │
│ Chicken piece                Extras        Both      ₹70.00           ₹60.00   ₹17.11     24.4%   ₹52.89  On POS   ✎ │
│   Batch output                                                                                                      │
│ Coke                         Beverages     Menu      ₹40.00            —       ₹22.00     55.0%   ₹18.00  On POS  ✎ ⋯ │
│   Stock item                                                                                                        │
│ Veg Pulao                    —             —          —                —       —          —       —       No price ✎ │
│   Recipe                                                                                                            │
└──────────────────────────────────────────────────────────────────────────────────────────────────────┘
Footer  1–25 of 41 sale items                                                ‹ 1 2 › · 25 / page
```

- **About:** "A sale item is anything the POS sells. Every item has one or more sizes: a simple item has one (Regular), a dish cooked once and sold as full plate, half plate and family pack has three. Each size has its own price and says what it uses from stock, which gives its food cost."
- **Item caption:** the kind (D26), plus "· {n} servings ▾" when more than one; that part is the expand button (D36). No other wording changes with the kind.
- **Expand (D36):** no arrow before the name, so every name lines up. On rows with 2+ servings the caption's "· {n} servings ▾" is a small text button (`aria-expanded`; ▴ when open). Serving sub-rows are indented under the name, with a lighter background and a left accent border. Clicking one opens Edit focused on that serving. Servings load when the row is expanded (skeleton row while loading).
- **Summary row (D36):** a row with several servings shows Sold as = the shared type or "Mixed" (outlined default chip); Price, Add-on, Food cost and Margin as min – max ranges (one value when equal, "—" when none); Food % = the highest serving's, coloured as usual, tooltip "Highest of {n} servings". A negative lowest margin is in the error colour.
- **Sold as** chip (outlined): Menu (default), Add-on (info), Both (success); "Mixed" (default) when servings differ.
- **Food %:** warning colour above 40%, error colour above 60%. The number is always shown, with the tooltip "Food cost is 64% of the price".
- **Add-on** column: "—" for Menu; tooltip with the add-on food-cost %.
- **Status** chip centred: "On POS" (success) / "No price yet" (default outlined).
- **Actions:** Edit (`edit_sale_item`) and a ⋯ menu on every row: **Remove from POS** (confirm in use case 04), or **Delete** for a sale-only item (use case 07).
- **＋ Add sale item** (`edit_sale_item`): see §6.
- **States:**
  - skeleton while loading, and a refresh bar;
  - empty: "Nothing on the POS yet. Add the dishes, items and combos you sell." with **＋ Add sale item**;
  - no match, with Clear filters;
  - error, with Retry.
- **Phone (< 600 px):** one card per item. Name + status on top; kind · menu section; price or range; food cost · % · margin for one size. With several sizes: "Show sizes" lists name · price · food % per size, each tappable to edit.
- **Export CSV:** disabled while loading; spinner while building; one line per size; `sale-items-YYYY-MM-DD.csv`.

## 2. Edit dialog — a sizes table (D27)

The dialog reads like a restaurant price list: one row per size, with what one serving uses and what it earns. `maxWidth="lg"`, full screen on phones. The table has fixed column widths (Size 170, Sold as 160, Price 125, Add-on price 125, One serving uses 215, Food cost 95, Food % 75, Margin 100 px), headers never wrap, and below that width it scrolls sideways inside its frame. An item with a single unit shows the unit inside the quantity field instead of a dropdown. An item with no cost yet reads "no cost yet (it updates after the first purchase or production)" in the caption.

- **Title:** "Add to POS — {name}" when adding (use case 04), otherwise "Edit sale item — {name}".
- **Caption:** "{Kind} · cost ₹30.00 per KG", which is the item's own cost per its main unit.

```
Menu section [ Main Course ▾ ]                                      ( ● Veg | ▲ Non-veg )

Servings and prices
┌──────────────┬───────────────────┬─────────┬──────────────┬──────────────────┬───────────┬────────┬─────────┬───┐
│ Serving      │ Sold as           │ Price   │ Add-on price │ One serving uses │ Food cost │ Food % │ Margin  │   │
├──────────────┼───────────────────┼─────────┼──────────────┼──────────────────┼───────────┼────────┼─────────┼───┤
│ [Full plate] │ [Menu item     ▾] │ [₹ 150] │      —       │ [300] [GM ▾]     │ ₹18.48    │ 12.3%  │ ₹131.52 │ 🗑 │
│ [Extra piece]│ [Add-on only   ▾] │    —    │ [₹ 60]       │ [1] [Pcs ▾]      │ ₹17.11    │ 28.5%  │ ₹42.89  │ 🗑 │
│ [Leg piece]  │ [Menu + add-on ▾] │ [₹ 70]  │ [₹ 60]       │ [1] [Pcs ▾]      │ ₹17.11    │ 24.4%  │ ₹52.89  │ 🗑 │
└──────────────┴───────────────────┴─────────┴──────────────┴──────────────────┴───────────┴────────┴─────────┴───┘
＋ Add serving   e.g. Half plate, Family pack, or a smaller amount in GM

Sold as: Menu item is sold on its own · Add-on only is an extra on another dish (e.g. extra cheese) · Menu + add-on is both, with two prices.
Food cost = what one serving uses × its cost. Food % shows amber above 40% and red above 60%.
                                                                                Cancel  [Save]
```

**Uses panel (D35, 2026-11-26).** A batch row, a sale-only dish and any serving that uses more than its own item show their uses as a summary, with an **Edit** button that opens a sub-row underneath. The panel starts **closed** for every serving. Opening it (**Choose what one serving uses**, **Edit**, or Save finding no uses) shows one empty line ready to fill when there is none.

```
│ [Full plate] │ [₹ 150] │ 4 items · editing below  [Done ▴] │ ₹64.04 │ 42.7% │ ₹85.96 │ 🗑 │
┌ One Full plate uses ─────────────────────────────────────────────────────────────────────────────┐
│ ITEM                                              QUANTITY           COST                          │
│ [Biryani rice ▾]                                  [300] [GM ▾]       ₹18.48                    🗑  │
│                                                   = 0.3 KG           ₹61.60 / KG                   │
│ [Chicken piece ▾]                                 [2      Pcs]       ₹34.22                    🗑  │
│                                                                      ₹17.11 / Pcs                  │
│ ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄ │
│ ＋ Add item   Everything one Full plate takes, e.g. rice 300 g…             Food cost ₹64.04       │
└──────────────────────────────────────────────────────────────────────────────────────────────────┘
```

- The item column takes the free width; quantity (210 px), cost (130 px) and remove (36 px) are fixed, under a small upper-case header row. The pickers have no floating "Item" label (the header names the column; it stays as the aria-label, via the shared `SearchableSelect` option `hideLabel`).
- Each line's cost shows the item's cost per unit under it ("₹17.11 / Pcs").
- The footer, below a dashed rule, has **＋ Add item** with its hint on the left and the serving's **Food cost** on the right, under the Cost column.
- While the panel is open the row's uses cell shows "{n} items · editing below" instead of repeating the list; closed, it shows the full summary ("Rice 300 g + Chicken 2 Pcs…").
- A quantity is tidied when the field loses focus: ".75" → "0.75", "2." → "2".
- On phones (< 900 px) each line stacks: item and 🗑, then quantity and cost; no header row.
- Lines are numbered on desktop (a small circle: info colour once an item is picked, grey while empty).
- **Empty line:** the picker reads "Search an item — rice, chicken, raita…"; quantity is a disabled field "Pick an item first"; cost is empty; a lone empty line has no 🗑. The footer reads "Pick an item to see the food cost" until something is picked.

A batch or dish with no uses yet shows **Choose what one serving uses** in that cell.

**Item picker in the uses panel.** Grouped, each heading with its count, in this order:
1. **From this batch (n)** (batches only; info heading and accent) — the batch's own outputs.
2. **Prepared items (n)** (info heading and accent) — caption "From {batch recipe names} · ₹x / KG". The batch names come from Prepared Items (`GetBatchOutputList`, `madeBy`); a user without that access sees "Prepared item · ₹x / KG".
3. One group per inventory type: **Semi-Finished**, **Raw Material**, then **Finished** and any other type (grey headings) — caption "₹x / KG", or "No cost yet".

The field's placeholder is "Search rice, chicken, raita…". The chosen item shows its plain name in the field. Grouping comes from optional `group` / `caption` / `tone` fields added to the shared `SearchableSelect` options; existing screens pass none and are unchanged.

| Column | Control | Rules |
|---|---|---|
| Serving | text, never blank (D34) | The first row starts as "Regular". Required, 1–50 characters, unique: "Name each serving", "{name} is already a serving of this item". While focused, chips *Regular · Half · Full · Small · Medium · Large* below it fill the name. |
| Sold as | select: Menu item · Add-on only · Menu + add-on | Default Menu item. It decides which price fields the row shows. |
| Price | number, currency prefix | For Menu item and Menu + add-on: ≥ 0, 2 decimals, optional (blank = "No price yet"). Shows "—" for Add-on only. |
| Add-on price | number, currency prefix | The column appears when any size is Add-on only or Menu + add-on. Required there ("Enter the add-on price"), 0 allowed. Shows "—" for Menu item. |
| One serving uses | qty + unit (the item's main and alternate units) | > 0. A converted hint shows under the field ("= 0.250 KG"). Batches use the sub-row instead. |
| Food cost / Food % / Margin | read-only, live | "—" until a price is entered; % in warning / error colour; a negative margin shows in error colour. |
| 🗑 | icon button | Shown with 2+ sizes. A saved size asks "Remove the Half plate size? It is no longer sold on the POS". |

**Sold as is chosen per size** (stored as Menu / AddOn / Both). Switching a size to Menu item drops its add-on price on save; switching to Add-on only drops its menu price. A Menu item size with no price shows "No price yet" on the list.

**Other rules**
- **Hidden fields.** PosPro variant is not shown; a stored value is kept unchanged (phase 3 maps variants in POS item mapping). There are no reorder arrows: rows keep the order they were added in, and the first row's price is the one mirrored to the item (D21).
- **＋ Add serving** adds a row whose uses are copied from the first row, with a name filled in (D34): a lone "Regular" becomes "Full" and the new row is "Half"; otherwise "Serving N". The new name is focused and selected. At 10 servings the button is disabled with the tooltip "An item can have at most 10 servings".
- **Opening at a size.** Opened from a size row on the list, the dialog highlights that row.
- **Errors.** API errors show in an Alert at the top, naming the size, and that row is highlighted. Closing with changes asks "Discard changes?".
- **Phone (< 600 px).** Each size is a card: Size, Sold as, the prices that apply, One serving uses, then a line "Food cost ₹7.50 · 7.5% · margin ₹92.50".

## 6. Add sale item (use cases 04 and 07)

A small dialog (`maxWidth="sm"`) titled "Add sale item".

```
( ● Sell an existing item        ○ Create a new item / combo )

Sell an existing item:   [ Search recipes, batches, batch outputs, raw materials… ▾ ]
                           RECIPE        Paneer Tikka · Plate
                           BATCH         Chicken Dum Biryani batch · Handi
                           BATCH OUTPUT  Chicken piece · Pcs
                           STOCK ITEM    Coke · Bottle

Create a new item / combo:  Name * [ Special Chicken Biryani ]
                            A dish or combo made only for selling — say what one serving uses next.
                                                                  Cancel  [Next]
```

- The choice is a two-option segmented control; the default is *Sell an existing item*.
- **Existing item.** A grouped `SearchableSelect` (shared `group` field) with the unit as caption. Empty: "Every item is already on the POS — or create a new item / combo."
- **New item.** A Name field (1–100 characters).
- **Next** opens the Edit dialog (§2) with the default size.
  - For a new item, the dialog title reads "New sale item — {name}" with caption "Sale-only", and a Name field sits in the top row before Menu section. The sizes table starts with **Choose what one serving uses**.
- **Deep link.** `?add={stockItemId}` opens this dialog with the item picked (D32).

## 3. Recipe and Prepared Item dialogs

- **Recipe (Finished):** **Selling on POS** keeps POS UOM, Conversion, Converted Qty and Image. The Price and Menu section fields are removed, and Veg / Non-Veg is removed from the details step. An info line sits at the top of the section:
  - "Sold at ₹150.00 · Main Course · Veg — edit in **Sale Items**";
  - "Sold in 3 sizes, ₹90.00 – ₹550.00 · Main Course — edit in **Sale Items**";
  - "Not on the POS yet — add it in **Sale Items**" (links to `/pos_configurations/sale_item?add={id}`, D32).
- **Prepared Item:** the same line (edit only).

## 4. Accessibility

- Segmented buttons are a labelled toggle group.
- Each size card is a `fieldset` with its name as legend.
- Colour never carries meaning alone (chips have text; % keeps its number).
- Cost strips are announced politely.
- Focus returns to the row's Edit after closing.
- The expand button has an `aria-label`: "Show servings of {name}" or "Hide servings of {name}".

## 10-point checklist

| # | Item | Where |
|---|---|---|
| 1 | Page anatomy | §1 |
| 2 | Responsive 360–1920 px | §1, §2 |
| 3 | Loading, refresh, empty, no-match, error | §1 |
| 4 | Dialog pattern and validation | §2 |
| 5 | Confirms / discard | §1, §2 |
| 6 | Permissions hide actions | §1 |
| 7 | Theme tokens only | all |
| 8 | Money in the company currency | §1, §2 |
| 9 | Accessibility | §4 |
| 10 | Exact on-screen text | use cases 01–05 |

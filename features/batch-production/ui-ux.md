# UI / UX — Batch Production

Follows `RMS_API/specs/UI_UX_STANDARDS.md`: §12 list recipe (Setting → Location is the reference), theme tokens only, dates in the company format, badges centred, numbers and Actions right-aligned, `SearchableSelect` for every picker.

## 1. Prepared Items list (`/admin/batch-output`) — new

```
PageHeader  Inventory › Batch Outputs                       [⟳] [＋ Add Batch Output]
            Items a batch recipe makes, such as biryani rice or chicken pieces.  About ▸
Filter bar  [Search name or alias]  [Category ▾]  [Location ▾]  [Status ▾]  Clear filters
┌ Card list ───────────────────────────────────────────────────────────────────────────┐
│ Name            Unit  Category   Made by                    Cost / unit         Status   Actions │
│ Biryani rice    Kg    Biryani    Chicken Dum Biryani batch  ₹61.60 / Kg Planned  Active  ✎ 🗑 ⏻ │
│ Biryani chicken Pcs   Biryani    Chicken Dum Biryani batch  ₹17.50 / Pcs Last 24 Nov  Active │
└──────────────────────────────────────────────────────────────────────────────────────┘
Footer  1–25 of 32 batch outputs                                         ‹ 1 2 ›
```

- Tab title "Prepared Items - RMS". About text: "A prepared item is a Finished item that a batch recipe makes when it is produced, like biryani rice or chicken pieces from one handi. …" (D17)
- **Made by**: up to two recipe names, then "+2 more" with a tooltip. None: "Not on a recipe yet" in secondary text.
- **Cost / unit**: amount right-aligned; chip "Planned" (outlined, default) or "Last production · 24 Nov 2026" (outlined, success). No cost: "No cost" in warning text.
- Actions: Edit · Delete (disabled with tooltip "In use: deactivate it instead" when used) · status switch. Hidden without the permission.
- States: skeleton rows on first load; refresh bar on refetch; empty "No prepared items yet. Add the items your batch recipes make." with the Add button; no match "No prepared items match these filters." with Clear filters; error with Retry.
- Phone (< 600 px): cards with name + status chip on top, unit · category, made by, cost, actions row.

## 2. Add / Edit Prepared Item dialog — new

Standard Add/Edit dialog (§12), `maxWidth="sm"`, full screen on phones.

| Field | Control | Rules |
|---|---|---|
| Name * | text | 1–100 chars, master character set |
| Alias | text | up to 100 |
| Unit * | `SearchableSelect` of units | read-only with "Can't change: already in use" when used |
| Alternate unit, Conversion | `SearchableSelect`, number | conversion > 0 when an alternate unit is chosen |
| Category, Sub-category | `SearchableSelect` | optional |
| Locations | `SearchableMultiSelect` | optional; every location ticked when adding; helper "Production also adds the item where it is made." |
| Reorder level | number | ≥ 0, in the unit |
| Shelf life (days) | number | ≥ 0 |
| Description | multiline | up to 500 |

- Shown at once: Name *, Unit *, Category (Finished Goods categories), Locations; then **Selling on the POS** (optional): Menu section (`SearchableSelect`), Price (currency prefix), Veg switch (D17). **More details** (collapsed; opens by itself on edit when any of its fields has a value): Alias, Alternate unit, Conversion, Sub-category, Reorder level, Shelf life, Description (D15).
- Edit only: an info line "Made by: Chicken Dum Biryani batch" (or "Not on a recipe yet").
- Footer: Cancel · **Save** (spinner, disabled while saving). Field errors under fields; API refusals in an Alert at the top; dialog stays open. Discard prompt when closing with changes.
- Confirms: switch off "Turn off Biryani rice? It won't be offered in recipes or stock screens." · delete "Delete Biryani rice? This can't be undone."

## 3. Recipe dialog — Outputs section — changed

Shown for Semi-Finished and Finished recipes (D16), below the ingredient lines.

```
OUTPUTS                                                         [＋ Add output]
Leave empty for a normal recipe. Add outputs when one cooking makes several stock items.
┌ Output item ▾            Default qty   Unit   Share %   Planned cost          ┐
│ Biryani rice             10            Kg     40        ₹616.00 · ₹61.60 / Kg  🗑 │
│ Biryani chicken piece    45            Pcs    50        ₹770.00 · ₹17.11 / Pcs 🗑 │
│ Biryani aloo             30            Pcs    10        ₹154.00 · ₹5.13 / Pcs  🗑 │
└ Shares: 100.00%  ✓                                        Batch cost ₹1,540.00 ┘
```

- Output item uses `SearchableSelect` fed by `GetBatchOutputSuggestion`; items already in the grid are left out. Its last choice, always shown, is **＋ New prepared item "…"**: it opens the Add Prepared Item dialog over the recipe with the typed name, and the new item is picked in that row after saving (`create_batch_output` only). Empty list: "No prepared items yet. Add them on Inventory → Prepared Items." with a link.
- Shares total in success colour at 100.00, error colour otherwise with "must total 100%".
- With any output row: Yield % read-only at 100 with the hint "The outputs carry the yield on a batch recipe". Manual cost switch hidden. The Cost card title becomes "Batch cost".
- Recipe list: a "Batch" chip (outlined, info) after the name; Cost / unit cell "Batch ₹1,540.00 · 3 outputs".
- Phone: each output row becomes a card (item on top; qty, share; planned cost; remove); total bar sticks to the section bottom.

## 4. Production — changed

**New production**: item picker rows for batch recipes carry the "Batch" chip. Quantity label "Batches", hint "1 batch = 1 Nos".

```
OUTPUTS
Output (pinned)    Unit  Standard  Actual [ ]  Variance  Share  Cost ₹    ₹ / unit
Biryani rice       Kg    10        [10   ]     0         40%    616.00    61.60
Biryani chicken    Pcs   45        [40   ]     −5 ⚠      50%    770.00    19.25
  40 Pcs is 11% below the standard 45 Pcs
Biryani aloo       Pcs   30        [30   ]     0         10%    154.00    5.13
```

- Variance over 10%: warning colour on the cell and the helper line; Save stays enabled.
- All Actuals 0: Save disabled with helper "Enter at least one output quantity".
- Sticky footer: Ingredients ₹ · Adjustments ₹ · Overhead ₹ · **Final ₹** · "3 outputs".
- **View** page: read-only Outputs table with the same columns plus Standard / Variance; Print adds the table to the PDF.
- **List**: item cell "Chicken Dum Biryani batch" + caption "3 outputs"; Unit ₹ column "—".
- 360 px: tables scroll sideways with the output name pinned; footer totals wrap above full-width buttons.

## 5. Accessibility and feedback

Every control labelled; the share total and variance warnings are announced (`aria-live="polite"`); chips have text, never colour alone; focus returns to the trigger after a dialog closes; toasts for every success message in the use cases.

## 10-point checklist

| # | Item | Where |
|---|---|---|
| 1 | Page anatomy (PageHeader, filter bar, card list, footer) | §1 |
| 2 | Responsive 360–1920 px | §1–§4 |
| 3 | Loading, refresh, empty, no-match, error | §1 |
| 4 | Dialog pattern and validation | §2, §3 |
| 5 | Confirms for destructive or irreversible actions | §2, §4 |
| 6 | Permissions hide actions | §1 |
| 7 | Theme tokens only, no hex | all |
| 8 | Dates in the company format | §1, §4 |
| 9 | Accessibility | §5 |
| 10 | Exact on-screen text | use cases 01–03 |

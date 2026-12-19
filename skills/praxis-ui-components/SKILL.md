---
name: praxis-ui-components
description: Use when building or redesigning app shells, sidebars, topbars, breadcrumbs, global menu search, login pages, KPI strips, data tables, column sorting, filters, searchable downward dropdowns, custom forms, or modals
---

# praxis-ui-components

Component, navigation, and interaction standards distilled from real data-dense civic web applications. Keeps high-density workflows fast, scannable, keyboard-safe, and free of decorative AI clutter.

**REQUIRED SUB-SKILL:** Load `praxis-ui-visual` for tokens/contrast and run `praxis-ui-gate` before final delivery.

## When to Use

- Creating or upgrading sidebar/topbar shells, mobile drawers, breadcrumbs, menu search, or login screens.
- Designing KPI summaries, dense tables, column sorting, filter bars, pagination, or export controls.
- Building custom searchable dropdowns, form inputs (currency/file/date/switch), modals, or confirmation dialogs.

## Non-Negotiable Component Rules

1. **Breadcrumb (Level 2+):** Always render consistent route breadcrumbs with dynamic context override, `truncate` + `title` tooltip, and `aria-current="page"` on the active node. Never drop breadcrumbs on sub-pages even when requested to "keep it minimal" without flagging the trade-off.
2. **Auto-Search on Long Menus & Filters:**
   - **Navigation (`>= 10` menu items or `>= 2` collapsible groups):** Include live menu search (`"Cari menu..."` / `Ctrl+K`, plus mobile drawer access) matching label + parent group.
   - **Dropdowns (`>= 6` options):** Auto-enable multi-word search inside `.pilih-panel` / `SearchableSelect`, with empty state `"Tidak ditemukan."` and auto-focus **only** on `(pointer: fine)` so mobile keyboards never jump open.
3. **Dropdowns Always Open Downward:** Set `bottom: auto; top: rect.bottom + 6;` via `position: fixed` or `createPortal(document.body)` (never flip upward). Outside modals, auto-nudge page scroll when space below `< 210px` with a 1-tick scroll-listener delay (`setTimeout(..., 0)` + `rAF`).
4. **Standard Column Sort:** Every sortable `<th>` uses `scope="col" aria-sort="none|ascending|descending"` wrapping a `<button>` with 3 icon states (neutral/asc/desc). Keep `null`/`NaN`/`'-'` **always last** on both directions, compare Indonesian text via `localeCompare('id', { numeric: true, sensitivity: 'base' })`, and sync `sort`/`dir` to URL query params.
5. **Calm KPI & Editorial Tables:** Prefer a unified `.pita-metrik` divider strip (zero repeating pastel icon boxes, zero unsemantic alternating colors). Tables use sentence-case sticky headers without vertical cell borders, flush reset inside cards, horizontal overflow affordance, frozen totals (`.jumlah-beku`) only when paired with `.tabel-gulir`, and `tr[data-href]` selection guard (`getSelection()`).
6. **Safe Actions, Forms, & Modals:** Separate destructive actions from primary/lock buttons. Replace `window.confirm()` with a focus-trapped custom dialog. Modal animations must end at `transform: none` **without `forwards`**. Use card footer `.simpan-kaki` instead of viewport `fixed bottom-0`/`sticky bottom-0` save bars. Format currency live with cursor preservation (`rAF`) and Excel paste support.

## References

- Shell, sidebar, zero-FOUC, mobile drawer, breadcrumb, global menu search, & login: [shell-and-navigation.md](./references/shell-and-navigation.md)
- KPI strips, dense tables, standard sort, filters, & pagination: [tables-and-filters.md](./references/tables-and-filters.md)
- Downward dropdowns, forms, modals, confirm dialogs, & micro-details: [dropdowns-forms-modals.md](./references/dropdowns-forms-modals.md)

## Rationalization Table

| Excuse | Reality |
|---|---|
| "25 SKPD options are fine in a native `<select>`." | Long lists require typing to filter (`>= 6` options threshold). Upgrade to searchable portal/fixed dropdown. |
| "Let dropdown flip upward near bottom of screen." | Upward flips cover triggers/headers inconsistently. Always open downward with auto-nudge + adaptive `maxHeight`. |
| "Keep `animation: modalIn forwards` with `scale(1)`." | Retains a CSS containing block that breaks `position: fixed` dropdowns inside the modal. End at `transform: none` with no `forwards`. |
| "Use `fixed bottom-0` sticky save bar with padding." | Still collides with mobile keyboards and nested scroll views. Place actions inside `.simpan-kaki` card footer. |
| "Check `window.confirm()` is quick enough." | Blocks main thread, hides context, and breaks visual consistency. Use a custom focus-trapped confirm dialog. |

## Red Flags

- Breadcrumb missing on level 2+ pages or truncated without `title`.
- `>= 10` sidebar items with no menu search.
- Dropdowns opening upward or clipped by `overflow: hidden`.
- Missing `aria-sort` or `null` values jumping to top when sorting descending.
- Repeating pastel icon boxes on KPIs, 3D glossy orbs or Lottie loops on login.
- `tr[data-href]` navigating while the user selects/copies text.

---

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

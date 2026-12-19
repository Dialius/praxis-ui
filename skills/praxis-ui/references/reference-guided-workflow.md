# Reference-Guided Workflow (Build, Redesign, & Rewrite from Reference)

Protocol for building (**Mode B**), redesigning (**Mode A**), or rewriting across frameworks (**Mode C**) based on any user-provided reference: screenshots, mockups, Figma exports, live URLs, local codebases/CSS, or design docs/PRDs. Compatible with both **Single-Agent** and **Multi-Agent** execution.

## 1. Core Principle

Study references deeply for **structure, hierarchy, rhythm, and interaction craft**, then filter them through Praxis UI's WCAG AA, anti-slop, and domain-parity rules. **Never clone blindly 1:1** (`R-30`) and **never copy reference bugs** or drop target app features.

## 2. Four-Step Protocol

### Step 1: Read-Only Reference Extraction (5 Dimensions)

Before writing target code, inspect the provided reference without altering it and extract:

1. **Palette & theme polarity:** primary, hover, accent, canvas, surface, border, muted text, semantic status colors, and whether Light/Dark toggle is present.
2. **Surface preset & typography:** pick **Solid Editorial** (default for ultra-dense forms/tables) or **Frosted Glossy Glass** (calibrated glossy/glass dashboard), plus radius hierarchy, shadow depth, font families, and `tabular-nums` usage.
3. **Layout shell & navigation:** persistent sidebar vs lightweight horizontal topbar, collapsible groups, topbar utilities, breadcrumb depth, menu search (`Ctrl+K` / inline), and mobile drawer behavior.
4. **Key components & micro-details:** KPI layout (`.pita-metrik` vs structured cards), table density/alignment/sort/pagination, filter bars, dropdown search/direction, modal anatomy, form controls, empty/loading/error states, and focus/scrollbar styling.
5. **Domain workflows (Mode B / Mode C):** role separation, onboarding/progressive gating, status transitions, approval/rejection notes, print sheets (F4/A4 landscape), and exports.

> **Multi-Agent rule:** In **Multi-Agent** mode, **Phase 1 Lead** performs Steps 1 and 2 **once** and distributes one locked Reference Spec to all Phase 2 workers so slices never drift visually.

### Step 2: Anti-Slop & Contrast Filter (Never Copy Reference Bugs)

Test and sanitize every extracted choice before applying it:

- **Verify contrast mathematically:** run `scripts/contrast-check.py` on every foreground/background pair extracted from the reference. Calibrate failing colors to `>= 4.5:1` (normal text) and `>= 3.0:1` (large `18px+` & non-text UI boundaries) instead of copying failing hexes.
- **Strip reference defects:** reject muddy glassmorphism (`alpha < 0.65`), neon/purple gradients, decorative 3D orbs, checkerboard KPIs, upward-flipping dropdowns, light-only login screens inside dark-mode apps, hardcoded dark popup text, silent `401`/`500` mock fallbacks, em dash (`U+2014`), mojibake encoding, and leaked dev/demo labels (`"akun demo"`).
- **Enforce locked Praxis UI upgrades** even when missing from the reference:
  - **Auto-search** on menus (`>= 10` items / `>= 2` groups) and dropdowns (`>= 6` options, always opening downward).
  - **Breadcrumb** on level 2+ pages (`truncate` + `title` + `aria-current="page"`).
  - **Column Sort** on data tables (`aria-sort`, 3 states, `null`/`'-'` last, `localeCompare('id', { numeric: true })`, URL sync).
- **Record 1-line design reason (`R-31`):** especially when selecting **Frosted Glossy Glass** (`R-10`), icon family (`R-04`), or accent palette (`R-37`).

### Step 3: Domain Adaptation & Feature Parity (`R-30`)

Translate the filtered Reference Spec into the target project cleanly:

- **No brand/data leaks:** replace reference logos, copy, dummy metrics, and names with the target app's real domain content (or honest labeled placeholders per `R-17`/`R-18`/`R-38`).
- **Mode A (Logic-Locked Redesign):** keep 100% of target backend logic, routes, helper math, form `name`/`action`, official print sheets, and **all native features** (notifications, inbox, exports, controls).
- **Mode B (Build New):** implement both the adapted UI spec and complete real workflows (role shell, state machine, honest empty/loading/error states).
- **Mode C (Cross-Framework Rewrite):** combine two read-only inputs in Phase 1 before coding:
  1. **Target Legacy Source Inventory** (100% routes, roles, statuses, payload keys preserving `snake_case` if backend stays, server-side integrations like `@csrf`/Excel/DomPDF, native features).
  2. **Filtered Reference Visual/UX Spec** (from Steps 1-2).
  Then migrate idiomatically per [stack-adaptation-and-migration.md](../../praxis-ui-code/references/stack-adaptation-and-migration.md).

### Step 4: Delivery Gate & Alignment Summary

After implementation:

1. Run full **`praxis-ui-gate`** (4-block Delivery Gate, `contrast-check.py`, 6 dark-mode traps, zero em dash `U+2014`, zero mojibake, zero silent `catch {}`, zero patch scripts `R-33`, and `R-35` click-through or explicit `not verified`).
2. Deliver a short **Adopted vs Calibrated / Upgraded from Reference** table so the user sees:
   - What patterns were adopted from the reference.
   - What reference defects were calibrated or stripped (with exact contrast ratios or rule IDs).
   - Which Praxis UI upgrades were added (breadcrumb, search, sort, states).
   - Confirmation of 100% feature/backend parity (Mode A / Mode C).

## 3. Red Flags

- Copying low-contrast colors, muddy glass, 3D orbs, or dead controls directly from a reference.
- Cloning a reference's brand name, logos, or fake KPI numbers into the target project.
- Dropping native target features (notifications, CSV export, filters, print) during a reference-guided redesign or rewrite.
- Letting multiple parallel workers interpret the reference independently instead of locking one spec in Phase 1 Lead.

---

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

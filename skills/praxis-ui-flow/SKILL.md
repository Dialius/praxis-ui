---
name: praxis-ui-flow
description: Use when mapping or fixing multi-role workflows, RBAC navigation, approval status transitions, empty/loading/error states, form-heavy pages, print layouts, or logic-locked UI redesigns
---

# praxis-ui-flow

Workflow architecture, multi-role navigation, state-machine integrity, and sensitive-area protection for real civic and operational web applications.

**REQUIRED SUB-SKILL:** Run `praxis-ui-gate` before final delivery (verify zero dead links `R-24`, real states `R-27`, click-through `R-35`).

## When to Use

- Choosing **Mode A (Logic-Locked Redesign)**, **Mode B (Build / Full Flow + UI)**, or **Mode C (Cross-Framework Rewrite)**.
- Separating internal vs external user shells, RBAC menus, onboarding gates, or approval pipelines.
- Restructuring long vertical pages with stacked forms into workspaces.
- Protecting official print layouts (F4/A4 landscape) or verifying runtime click-through.

## Core Rules

1. **Enforce Mode A (Logic-Locked Redesign):** Never edit Controllers, Services, Models, Migrations, Routes, helper calculations (e.g. `miliar()`, `rupiah()`), or form `name`/`action` attributes during a visual redesign. Report existing logic bugs separately for user approval.
2. **Adaptive Role Shells & Progressive Gating:** Internal operators with dense menus get a persistent sidebar ordered by business workflow (with queue badges only for real pending actions). External roles with `<= 5` items get a lightweight horizontal topbar. Explain locked features explicitly (`"Tersedia setelah akun terverifikasi"`) with a completion checklist/stepper and autosave status. Include self-delete guards on user tables.
3. **Strict Status State Machine:** Enforce `draft -> submitted -> verified -> published` in the service layer (not UI hiding alone). Reject/return requires a non-empty `review_note` (disabled submit until filled) and clears downstream timestamps. Direct admin publish requires an explicit warning modal (`DirectPublishDialog`) and mandatory source note. Log audit history (`old -> new`).
4. **Declutter Vertical Pages:** Break stacked forms using **Tabbed Workspaces**, **Master-Detail** splits, on-demand modals, or `<details class="impor-lipat">` (closed when data exists, auto-open when empty).
5. **Honest States & Zero Silent Fallback:** Provide contextual Empty states (first run vs filtered empty + `"Reset filter"` vs queue empty), flicker-free Loading (`190-240ms` debounce, `240-320ms` min spinner, or adaptive skeletons), and explicit Error states. **Never** swallow `401`/`500` API errors into silent mock fallback arrays.
6. **Lock Print & Builder Surfaces:** Isolate F4 official print CSS (`215mm 330mm`, `Arial 9pt`, `.alat` `print:hidden`), A4 landscape timelines (`@page linimasa`), and WYSIWYG builder drag handles (`.no-drag`, `pointer-events-none` on inner widget content).
7. **Honest Runtime Verification (`R-35`):** Never claim `PASS` without recorded click-through evidence. If user skips runtime clicks, mark `R-35` **not verified** and list the residual risk.
8. **Mode C Rewrite Parity:** Before rewriting across frameworks, inventory 100% of source routes, roles, statuses, payload keys, print sheets, and native features (notifications, exports, search, controls). Cross-check parity before final delivery.

## References

- Workspaces, adaptive RBAC shells, onboarding gating, state machine, & UI states: [role-and-status-patterns.md](./references/role-and-status-patterns.md)
- Mode A locks, F4 & A4 landscape print rules, WYSIWYG builders, & click-through protocol: [print-and-sensitive-locks.md](./references/print-and-sensitive-locks.md)

## Rationalization Table

| Excuse | Reality |
|---|---|
| "Fix `miliar()` and clean up `name` attrs while redesigning." | Breaks backend/test contracts in Mode A. Log as a separate proposal and keep backend locked. |
| "Use one sidebar for both 25-menu Admin and 4-menu External users." | Overloads external users. Use a lightweight topbar for `<= 5` items with progressive gating. |
| "Fall back to mock users on `401` so the screen stays pretty." | Masks auth/security failures with fake data (`stop-slop`). Show error state / redirect to login. |
| "Skip click-through, the markup looks fine." | Untested handlers ship dead buttons (`R-26`/`R-35`). Run click-through or explicitly report unverified. |

## Red Flags

- Global `table { font-size: ... }` leaking into official F4 print sheets.
- Admin bypassing `draft -> published` with no warning dialog, reason, or audit log.
- Empty state reading only `"No data"`.
- Silent `catch` falling back to dummy data on HTTP errors.

---

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

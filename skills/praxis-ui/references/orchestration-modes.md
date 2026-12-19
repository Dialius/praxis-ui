# Orchestration Modes: Single-Agent vs Multi-Agent

Topology guide for running `praxis-ui` with one agent or a coordinated multi-agent team without losing visual consistency, shared contracts, or anti-slop discipline.

## 1. Choosing the Right Topology

| Scope / User Intent | Topology | Rationale |
|---|---|---|
| 1-3 pages, targeted fix, audit, comment cleanup, or token tune | **Single-Agent (Default)** | Lower coordination overhead; one context holds tokens, shell, and verification cleanly. |
| `>= 4` independent pages/modules, full-app redesign, or **Mode C cross-framework rewrite** | **Multi-Agent** | Parallelizes independent module edits safely once shared foundation is locked. |
| User explicitly asks for `"single agent"` or `"multi-agent"` / `"tim agent"` | **Honor user choice** | Explicit instruction overrides default heuristic. |

## 2. Single-Agent Execution Order

Run phases strictly in sequence so downstream pages inherit locked decisions:

1. **Detect & Lock:** Classify Mode (`A` / `B` / `C` / `After`), detect stack (`package.json`, `composer.json`, configs), check `R-37` brand direction, and read only needed sub-skills.
2. **Foundation:** Lock CSS tokens, typography (`@fontsource*`), dark mode variant, shell (sidebar or topbar), breadcrumb, menu search, and reusable components/services.
3. **Pages & Flows:** Build or migrate pages one module at a time, honoring Mode A locks or Mode C parity inventory.
4. **Verify (`praxis-ui-gate`):** Run `contrast-check.py`, 4-block Delivery Gate, 6 dark-mode traps, empty/loading/error states, and `R-35` click-through (or mark unverified).
5. **Report:** Deliver concise summary plus before/after review checklist for multi-page changes.

## 3. Multi-Agent Execution Protocol (3 Strict Phases)

Never parallelize foundation files or shared design tokens. Parallel agents working on competing CSS tokens or shells create drift and merge conflicts.

### Phase 1: Lead Agent (Single Owner, Sequential)

Before dispatching any parallel worker, **one Lead agent** owns and locks:

- **Mode & Stack contract:** Mode (`A` / `B` / `C` / `After`), target framework conventions, and TypeScript/route/payload types (`snake_case` or API contract preserved).
- **Source inventory (Mode C):** Complete list of source routes, roles, statuses, payloads, native features, and print locks so workers never drop capabilities.
- **Visual foundation:** CSS design tokens (`@theme`, `:root`, `.dark`), fonts, radii, contrast-verified palette (`contrast-check.py`).
- **Shared shell & primitives:** Layout shell (admin sidebar or external topbar), breadcrumb, menu search (`>= 10` items / `>= 2` groups), downward portal dropdown (`>= 6` options), modal wrapper, table sort helper, KPI ribbon, empty/loading/error states, and service layer contract.
- **Work-item partitioning:** Assign each worker an **exclusive file ownership list** (zero overlapping paths).

### Phase 2: Parallel Workers (Exclusive File Ownership)

Each worker receives:

- The exact Mode (`A` / `B` / `C`), stack guide, locked token/component imports, and **only** the minimal sub-skills needed for its slice.
- Its exclusive directory/file list (for example: Worker 1 owns `src/modules/usulan/*`, Worker 2 owns `src/modules/laporan/*`, Worker 3 owns `src/modules/pengguna/*`).
- The explicit **Do Not Touch** list: global CSS tokens, layout shell, router root, shared components, lockfiles, backend controllers (in Mode A), or another worker's folder.

Worker rules:

- Reuse Lead's shared tokens, shell, dropdown, modal, table sort, and service wrappers. Never duplicate helper JS or invent new raw hex colors.
- If a worker hits a missing shared component or contract gap, **report back to Lead** instead of editing shared files directly.
- Run local typecheck/lint/build check for its own slice before reporting done.

### Phase 3: Independent Judge (Final Verification Gate)

After all workers finish and integrate, an **independent Judge agent** (ideally a fresh read-only review pass, not an author of the slices) runs:

1. **Full `praxis-ui-gate`:** 4-block Delivery Gate (Anti-Slop, WCAG AA, Copywriting, Mobile & Comment Hygiene).
2. **Automated checks:** `scripts/contrast-check.py` on any new color pairs, zero em dash (`U+2014`), zero mojibake, zero leaked dev/demo labels, zero silent `catch {}` or mock HTTP fallbacks, zero leftover patch scripts (`R-33`).
3. **6 Dark-Mode Traps:** login screen dark parity, disabled pagination contrast, reactive charts/maps, popup text readability, visible action buttons (`+ Tambah`, timeline, `Ctrl+K`), muted green dropdown surfaces.
4. **Parity & Flow Check:** Mode A backend locks intact, or Mode C feature/route/role/status parity verified against Phase 1 inventory.
5. **Runtime `R-35`:** Click-through evidence recorded (or explicitly flagged `not verified` with residual risk).
6. **Before/After Summary:** Compile one unified review checklist for the user.

## 4. Handoff Template (Lead to Worker)

```text
Task: <module name>
Mode: <A | B | C>
Stack: <detected target stack>
Owned paths (edit ONLY here): <explicit paths>
Locked shared imports (reuse, do NOT edit): <tokens, shell, shared components, services>
Parity / Flow checklist: <routes, roles, statuses, payloads, native features>
Required sub-skills: <minimal subset, e.g. praxis-ui-components, praxis-ui-code>
Constraints: no raw hex, no em dash (U+2014), no silent catch, no duplicate dropdown/modal JS
Done when: <module compiles cleanly and reports any gaps to Lead>
```

---

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

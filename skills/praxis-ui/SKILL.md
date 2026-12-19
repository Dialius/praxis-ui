---
name: praxis-ui
description: Use when building, redesigning, rewriting, migrating, reviewing, or auditing web app UI, UX, workflows, tables, filters, dark mode, glossy/glass dashboards, or frontend code; also triggers on references/mockups/screenshots, "redesign dari referensi", "rewrite ke React/Vue/Next/Nuxt", "rapikan UI/UX", "alur web", "anti slop", "gaya mas aceng", or "aceng" to route automatically to the right Praxis UI sub-skills
---

# praxis-ui

Single-mention adaptive router for the **Praxis UI** modular skill suite. Call `praxis-ui` once and load **only** the sub-skills needed for the active task, or mention any specialist sub-skill directly (`praxis-ui-visual`, `praxis-ui-components`, `praxis-ui-flow`, `praxis-ui-code`, `praxis-ui-gate`).

## Step 1: Classify Mode

1. **Mode A (Redesign, Logic-Locked):** Visual, color, layout, table, or form redesign on an existing app. Lock backend, routes, helper math, form `name`/`action`, and official print layouts.
2. **Mode B (Build / Full Flow + UI):** New module/app or explicit workflow, RBAC, navigation, or state-machine changes.
3. **Mode C (Cross-Framework Rewrite / Migration):** Rewrite or port an app across stacks (for example Laravel Blade to React+TS, Vue to Next.js, Nuxt, SvelteKit, Angular, or Vanilla) with 100% route, payload, role, and feature parity.
4. **Mode After (Audit Only):** Numbered findings report (`HIGH` / `MEDIUM` / `LOW`) with no edits until user approves items.

**Reference-Guided Overlay (works with Mode A, B, or C):** When the user supplies references (screenshots, mockups, live URLs, local repos, or design docs), follow [reference-guided-workflow.md](./references/reference-guided-workflow.md): extract visual/UX DNA, calibrate contrast, filter out reference defects/AI slop, and never drop target native features.

## Step 1.5: Execution Topology (Single-Agent vs Multi-Agent)

- **Single-Agent (default):** 1-3 pages, targeted fixes, audits, or comment cleanup. Run steps sequentially in one context.
- **Multi-Agent:** `>= 4` independent pages/modules, full-app redesign, Mode C rewrite, or when user asks for a team. Enforce 3 phases: **Phase 1 Lead** (locks tokens, shell, shared components, contracts), **Phase 2 Parallel Workers** (exclusive file ownership per module), **Phase 3 Independent Judge** (full `praxis-ui-gate`, parity, `R-35`).

See [orchestration-modes.md](./references/orchestration-modes.md) for handoff rules and boundaries.

## Step 2: Load Only Needed Sub-Skills (Progressive Disclosure)

| Task Type | Load Required Sub-Skills |
|---|---|
| Colors, tokens, typography, dark mode (Mode A) | `praxis-ui-visual`, `praxis-ui-code`, `praxis-ui-gate` |
| Dense page, tables, sort, dropdowns, modals (Mode A) | `praxis-ui-visual`, `praxis-ui-components`, `praxis-ui-code`, `praxis-ui-gate` |
| New module/app with multi-role workflow (Mode B) | `praxis-ui-visual`, `praxis-ui-components`, `praxis-ui-flow`, `praxis-ui-code`, `praxis-ui-gate` |
| Cross-framework rewrite / migration (Mode C) | `praxis-ui-visual`, `praxis-ui-components`, `praxis-ui-flow`, `praxis-ui-code`, `praxis-ui-gate` |
| Build / redesign / rewrite from reference (image, URL, repo) | Load mode sub-skills + read `./references/reference-guided-workflow.md` |
| Audit existing UI (Mode After) | `praxis-ui-visual`, `praxis-ui-components`, `praxis-ui-flow`, `praxis-ui-gate` |
| Review/fix flows, roles, states, print locks | `praxis-ui-flow`, `praxis-ui-gate` |
| Clean UI code comments or refactor helpers | `praxis-ui-code` (optional `praxis-ui-gate` for comment check) |
| Copywriting / CTA / empty-state microcopy | `praxis-ui-gate` (optional `praxis-ui-flow`) |

Use sub-skill names only (for example: `REQUIRED SUB-SKILL: praxis-ui-visual`). Do not force-load unused sub-skills.

## Step 3: Always Honor Locked User Rules

- **Auto-search** on menus (`>= 10` items / `>= 2` groups) and dropdowns (`>= 6` options, always opening downward).
- **Breadcrumb** on level 2+ pages (`truncate` + `title` + `aria-current="page"`).
- **Column Sort** on data tables (`aria-sort`, 3 states, `null`/`'-'` last, `localeCompare('id', { numeric: true })`, URL sync).
- **Real redesign & review guide:** Deliver visible structural UX upgrades without copying references 1:1 or dropping native features (notifications, inbox, controls). End multi-page redesigns with a short before/after review checklist.
- **Direction check (`R-37`):** Never force one brand palette onto a new project; ask for brand colors once or label `"draft without direction"` (`ENERGY 1 / RHYTHM 1 / MOTION 1`).

## References

- Distilled universal DNA vs opt-in brand recipes: [design-dna-summary.md](./references/design-dna-summary.md)
- Locked user requirements & micro-detail checklist: [user-mentions.md](./references/user-mentions.md)
- Single-Agent vs Multi-Agent orchestration protocol: [orchestration-modes.md](./references/orchestration-modes.md)
- Build/redesign/rewrite from user-provided references: [reference-guided-workflow.md](./references/reference-guided-workflow.md)

## Red Flags

- Loading all 5 sub-skills for a single-file comment cleanup (wastes context).
- Skipping `praxis-ui-gate` before delivering UI changes.
- Editing backend/helper logic during a Mode A redesign.
- Using em dash (`U+2014`) in UI text, code comments, or reports.

---

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

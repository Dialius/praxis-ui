---
name: praxis-ui-gate
description: Use when auditing web UI, checking WCAG AA contrast, reviewing copywriting, validating mobile tap targets, cleaning code comments, or verifying an app before delivery against AI slop
---

# praxis-ui-gate

Final quality and anti-slop gate for all UI, UX, copywriting, accessibility, mobile, and code-comment work. Consolidates the 38 `antislop` rules, 5 `antislop-*` sub-skills, 5 `stop-slop` guards, and mathematical WCAG checking.

**Core law:** A deliverable handed over with any Hard Gate FAIL, unverified contrast, or fabricated data is unfinished, not shipped. Violating the letter of a rule is violating its spirit.

## When to Use

- Auditing an existing UI (`Mode After`) or gating new UI before delivery (`Mode During`).
- Checking color contrast, em dashes, marketing buzzwords, fake KPI numbers, or dead links.
- Cleaning decorative code comments or rejecting external CSS patch scripts.
- Resolving tension between anti-slop rules and intentional brand choices (`lucide-react`, dark mode, directionless drafts).

## Mode Selection

Ask (or confirm from prompt) before editing in `Mode After`:
- **Mode 1 (During):** Apply rules while building; end with the 4-block Delivery Gate report.
- **Mode 2 (After):** Produce numbered findings (`HIGH` = Hard Gate, `MEDIUM` = Purpose-Gate, `LOW` = Quality Locks) citing `R-XX`. Fix only user-approved items.

## Mandatory Hard Gates (Zero Exceptions)

1. **No em dash (`U+2014`)** anywhere in UI text, copy, prose, or code comments (`R-02`). Use comma, period, colon, or parentheses. Do not slip em dashes into audit reports either.
2. **Verify contrast mathematically** (`R-25`): run `python scripts/contrast-check.py "<fg>" "<bg>"` inside this skill folder. Never assert AA compliance from memory or eye estimates. Normal text >= `4.5:1`, large text (18px+) and non-text UI boundaries >= `3.0:1`.
3. **Real data or honest placeholder** (`R-17`, `R-18`, `R-36`, `R-38`): no invented KPIs, deltas (`+14%`), fake users, or unverifiable claims. Label mock/prototype values explicitly where the user sees them.
4. **No external CSS/source patch scripts** (`R-33`): string-replace helpers (e.g. `patch_dark.py`) are an automatic **Hard Gate FAIL**. Build styles directly in source tokens/classes.
5. **Direction required** (`R-37`): never invent a brand palette silently without `DESIGN.md` or user direction. If user cannot be asked, label output `"draft without direction"` with dials `ENERGY 1 / RHYTHM 1 / MOTION 1`.
6. **Touch, modal & encoding resilience** (`R-03`, `R-32`): tap targets >= `44x44px` on mobile, zero horizontal overflow, visible focus ring, 1 scroll area per modal with full `fixed inset-0 h-dvh` backdrop blur and locked body scroll, `Escape` closes modals, zero mojibake encoding errors, zero leaked dev text (`"akun demo"`), no dead controls (`R-24`, `R-26`), 3 data states (`R-27`), and recorded click-through (`R-35`).

## References (Load Only What Applies)

- Full 4-block PASS/FAIL Delivery Gate report: [delivery-gate-checklist.md](./references/delivery-gate-checklist.md)
- Copywriting bans, human voice, WCAG AA table & keyboard rules: [copywriting-and-human-rules.md](./references/copywriting-and-human-rules.md)
- Mobile reflow, comment hygiene (`antislop-code`), & `stop-slop` guards: [mobile-and-code-comments.md](./references/mobile-and-code-comments.md)
- Icon (`R-04`), direction (`R-37`), dark mode (`R-21`), & conflict resolution: [conflict-resolution.md](./references/conflict-resolution.md)

## Rationalization Table

| Excuse | Reality |
|---|---|
| "Demo is in 2 minutes, just say PASS." | Never claim PASS over a FAIL. Report `FAIL` with prioritized fixes; let user approve hotfixes. |
| "I already know `#3B82F6` or `#64748B` ratios." | Run `scripts/contrast-check.py` and print the output. Memory hallucinates edge pairs. |
| "Leave `patch_dark.py` alone, user only asked for comments." | Keep edits inside user scope, but still record `R-33 FAIL` as a blocking Hard Gate finding in the report. |
| "I will pick a clean palette since there is no `DESIGN.md`." | Guessing brand direction violates `R-37`. Ask once, or label `"draft without direction"` with `1/1/1` dials. |
| "`lucide-react` is AI slop, delete it all." | Consistency with a written one-line reason passes `R-04`. Only unmotivated/cliche icons fail. |

## Red Flags - Stop Immediately

- Em dash (`U+2014`) in UI copy or your own audit response.
- Contrast claim without `contrast-check.py` output.
- Saying "PASS with minor notes" when a Hard Gate rule failed.
- Leaving `patch_*.py` or silent `catch` blocks unflagged.
- Editing executable code during a comments-only cleanup.

---

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

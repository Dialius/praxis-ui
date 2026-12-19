---
name: praxis-ui-code
description: Use when writing, refactoring, or migrating frontend code across Laravel Blade+Alpine, Inertia+Vue 3, React+Vite+TypeScript, Next.js, Nuxt, SvelteKit, Angular, or Vanilla with Tailwind, cleaning UI comments, or fixing formatting/CSV/submit bugs
---

# praxis-ui-code

Clean, modular frontend coding patterns across supported stacks and cross-framework rewrites (`Mode C`), aligned with `stop-slop` honesty guards and `antislop-code` comment hygiene.

**REQUIRED SUB-SKILL:** Run `praxis-ui-gate` before final delivery (verify zero patch scripts `R-33`, clean comments, no silent failures).

## When to Use

- Structuring a React+Vite+TS modular app, Inertia+Vue 3 feature, or Laravel Blade+Alpine progressive-enhancement script.
- Refactoring duplicated dropdown/form/modal JS or fixing subtle bugs (lost POST submitter `name`/`value`, timezone date shift, unsafe CSV export).
- Cleaning AI-slop comments without touching executable logic.

## Cross-Stack Core Rules

0. **Auto-Detect & Adapt to Target Stack:** Inspect `package.json`, `composer.json`, `vite.config.*`, `tsconfig.json`, `next.config.*`, `nuxt.config.*`, `svelte.config.*`, `angular.json`, and CSS files before coding. Translate patterns idiomatically (`<Teleport>` in Vue/Nuxt, `createPortal` in React/Next, CDK Overlay in Angular, single `ui.js` in Blade/Vanilla). For **Mode C** cross-framework rewrites, lock source inventory and preserve API payload casing (`snake_case` if backend stays) before migrating.
1. **One Source of Tokens:** Define colors, fonts, radii, and dark variants (`@custom-variant dark (&:where(.dark, .dark *));`) in CSS tokens, never scattered raw hexes.
2. **Modular Boundaries (React/TS):** Separate `src/app/`, `src/shared/`, `src/modules/<fitur>/{pages,components,services,types}`, and `src/data/mock/*.json`. Pages must **never** import mock JSON directly; always go through `services/*.service.ts`. Enforce `import type` (`verbatimModuleSyntax: true`).
3. **Centralized Progressive Enhancement (Blade/Alpine):** Put searchable dropdowns, file inputs, currency masking, confirm dialogs, and double-submit guards inside one `ui.js` (with `MutationObserver` for `x-if`/`x-for` cleanup), never copy-pasted across views. Add `[x-cloak] { display: none !important; }`.
4. **Safe Submit, Dates, Empty Values, & CSV:**
   - Disable POST submit buttons on **`setTimeout(..., 0)`** (never synchronously) so the clicked button's `name`/`value` still submits; reset on `pageshow`.
   - Parse `YYYY-MM-DD` with `'T00:00:00'` (or local `new Date(y, m - 1, d)`) to prevent timezone day shifts.
   - Use **`'-'`** consistently as the empty display fallback (never em dash `U+2014`).
   - Export CSV with UTF-8 BOM `\uFEFF`, `;` separator (Indonesian Excel), RFC 4180 quoting, and formula-injection guard (`'` before `= + - @ \t \r`).
5. **No Silent Catch & No Patch Scripts:** Never ship empty `catch {}` or silent mock fallbacks. Never modify CSS/source via external `str.replace` scripts (`R-33`).
6. **Comment Hygiene (`antislop-code`):** Keep 1-2 line comments explaining *why* (workarounds, constraints, business rules). Delete decorative banners (`// ===`), obvious echoes, step narration, emojis, and vague `// TODO: fix later`.

## Stack Guides & Example

- Auto-detection, cross-framework matrix & Mode C rewrite protocol: [stack-adaptation-and-migration.md](./references/stack-adaptation-and-migration.md)
- Laravel Blade + Alpine.js + `ui.js`: [stack-laravel-blade-alpine.md](./references/stack-laravel-blade-alpine.md)
- Laravel + Inertia.js + Vue 3 + TypeScript: [stack-inertia-vue.md](./references/stack-inertia-vue.md)
- React 19 + Vite + TypeScript + Tailwind v4: [stack-react-vite-ts.md](./references/stack-react-vite-ts.md)
- Reference folder layout & minimal clean snippets: [modular-structure.md](./examples/modular-structure.md)

## Rationalization Table

| Excuse | Reality |
|---|---|
| "Import `mock.json` straight into `pages/` for speed." | Couples UI to mock files and complicates API swap. Wrap in `services/*.service.ts`. |
| "Use `useEffect` to reset modal form state." | Causes stale-frame flicker and extra renders. Use `if (!open) return null` + `key` prop. |
| "Use `'-'`, `'–'`, or em dash interchangeably." | `R-02` bans em dash. Standardize UI empty fallback to `'-'`; keep CSV cells `''`. |
| "Disable submit button immediately inside `submit`." | Drops the clicked button's `name`/`value` from POST payload. Defer via `setTimeout(..., 0)`. |

## Red Flags

- `catch (e) {}` or mock fallback hiding HTTP errors.
- `new Date('YYYY-MM-DD')` without local time handling.
- Duplicate dropdown/modal scripts pasted across views.
- Unused Vite template files left in repo (e.g. default `src/App.css`).

---

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

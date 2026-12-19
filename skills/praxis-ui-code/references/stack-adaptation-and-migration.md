# Stack Adaptation & Cross-Framework Migration (`Mode C`)

Guide for auto-detecting the project stack, translating every Praxis UI interaction pattern idiomatically to any frontend framework, and executing safe **Mode C** cross-framework rewrites without losing routes, API contracts, or native features.

## 1. Step 0: Auto-Detect Target Stack

Inspect the workspace root **before** proposing structure or writing code:

| Signal File / Dependency | Detected Stack | Key Adaptation Notes |
|---|---|---|
| `composer.json` (`laravel/framework`) + `resources/views/*.blade.php` (+ `alpinejs`) | **Laravel Blade + Alpine.js** | Centralize progressive enhancement in one `ui.js`; keep `[x-cloak]`. |
| `composer.json` + `@inertiajs/vue3` or `vue` + `inertia` | **Inertia.js + Vue 3** | Use `<Teleport to="body">`, `useForm`, `router.get` URL sync, `<Link>`. |
| `next.config.*` + `next` | **Next.js (App or Pages Router)** | Respect `'use client'` boundaries; keep Server Components data-only; sync URL via `useSearchParams` + `useRouter`. |
| `nuxt.config.*` + `nuxt` | **Nuxt 3/4 (Vue)** | SSR-safe guards (`<ClientOnly>` for map/chart/portal); `useRoute` + `useRouter` / `navigateTo`; `<Teleport>`. |
| `svelte.config.*` + `@sveltejs/kit` | **SvelteKit** | Actions/portals for downward dropdown; `{#if open}` unmount reset; `$page.url.searchParams` sync. |
| `angular.json` + `@angular/core` | **Angular** | CDK Overlay for downward dropdown; `@if (open)` unmount; `ActivatedRoute` / `Router` queryParam sync. |
| `vite.config.*` + `react` (+ `tsconfig.json`) | **React + Vite (+ TypeScript)** | Modular `src/modules/<feature>/`; `createPortal`; `if (!open) return null` + `key`; `import type`. |
| Plain HTML / CSS / JS (no framework) | **Vanilla HTML/CSS/JS** | Single ES module `ui.js` with `MutationObserver`, native `<dialog>` or `aria-modal`, `URLSearchParams`. |
| `tailwind.config.*` or `@import "tailwindcss"` in CSS | **Tailwind v3 vs v4** | v4 uses `@theme` + `@custom-variant dark (&:where(.dark, .dark *));`; v3 uses `darkMode: 'class'`. |

Never assume React, Vue, or Laravel until confirmed by files. If both a source stack and a target stack exist (Mode C), document both explicitly.

## 2. Cross-Framework Pattern Translation Matrix

Translate **behavior and invariants**, never copy syntax blindly across frameworks.

| Praxis UI Pattern | Blade + Alpine | Inertia + Vue 3 / Nuxt | React + Vite / Next.js | SvelteKit | Angular | Vanilla JS |
|---|---|---|---|---|---|---|
| **Downward portal dropdown (`>= 6` options, `bottom: auto`)** | One `ui.js` moving menu to `document.body` (`fixed`) | `<Teleport to="body">` + `position: fixed` | `createPortal(..., document.body)` (`'use client'` in Next) | Portal action appending node to `document.body` | Angular CDK Overlay (`FlexibleConnectedPositionStrategy` bottom-only) | Single `ui.js` appending menu to `document.body` |
| **Modal state reset (no stale flicker, `transform: none` end)** | `x-if` / server partial + reset on open | `v-if="open"` + `:key="recordId"` | `if (!open) return null` + `key={recordId}` | `{#if open}` + `{#key recordId}` | `@if (open)` mounting fresh child component | Remove/recreate inner form node or explicit `.reset()` before show |
| **Dark mode toggle & parity** | `.dark` on `<html>`, `localStorage`, pre-paint `<head>` script | Same pre-paint script; reactive chart/map theme watcher | Same pre-paint script; theme context or CSS vars | Same pre-paint script; `onMount` listener | Same pre-paint script; theme service signal | Same pre-paint script; `classList.toggle('dark')` |
| **Filter & column Sort URL sync** | Query string GET form + `aria-sort` links | `router.get` (Inertia) / `useRoute`+`useRouter` (Nuxt) | `useSearchParams` + `useNavigate` / `useRouter` | `$page.url.searchParams` + `goto(..., { replaceState: true })` | `ActivatedRoute` + `router.navigate([], { queryParams })` | `history.replaceState` + `URLSearchParams` |
| **Safe POST double-submit guard** | `setTimeout(() => btn.disabled = true, 0)` + `pageshow` reset | `form.processing` (Inertia) or `submitting` ref | `isSubmitting` state; defer native button disable via `setTimeout(..., 0)` | `use:enhance` submitting state or `setTimeout(..., 0)` | Reactive form `submitting` flag + `finalize()` | `setTimeout(..., 0)` disable + `pageshow` reset |
| **Empty display fallback & CSV export** | Shared helper returning `'-'`; UTF-8 BOM `\uFEFF` + `;` + formula guard `'` | Shared TS helper in `utils/` | Shared TS helper in `src/shared/utils/` | Shared TS helper in `$lib/utils/` | Shared pipe/service helper | Shared ES module helper |
| **Data/API boundary** | Controller/ViewModel -> Blade | Controller props / `services/` | `services/*.service.ts` (never raw JSON in pages) | `+page.server.ts` / `services/` | Injectable `*.service.ts` | `api.js` module |

## 3. Mode C Protocol: Cross-Framework Rewrite / Migration

Follow these 4 strict phases when rewriting from one stack to another (for example: Laravel Blade -> React+TS, Vue -> Next.js, or legacy JS -> Nuxt):

### Step 1: Read-Only Source Inventory (Lock Contract First)

Before writing target code, catalog 100% of the source app without editing it:

- **Routes & navigation:** Every URL, nested path (for breadcrumb depth), query param, sidebar/topbar group, and menu badge count source.
- **Roles & permissions:** Which roles see which shell, routes, actions, and progressive gating locks.
- **Statuses & transitions:** State machine paths, required rejection notes, audit logs, and direct-publish guards.
- **API & payload contracts:** Exact endpoint paths, HTTP methods, request/response field casing (preserve `snake_case` if backend stays unchanged), validation rules, and error statuses (`401`, `403`, `422`, `500`).
- **Native features & micro-details:** Notifications, inbox/messages, search (`Ctrl+K`), export CSV/Excel, print sheets (F4/A4 landscape), self-delete guards, empty/loading/error states, and dark mode coverage.

Save this inventory briefly in the active plan/handoff so zero features disappear silently during rewrite.

### Step 2: Build Target Foundation (Single Owner)

Set up the target project cleanly before migrating screens:

- CSS design tokens (Tailwind v4 `@theme` + `@custom-variant dark` or stack equivalent), offline fonts (`@fontsource*`), radii, contrast-verified palette.
- Adaptive layout shell (admin sidebar or external topbar), breadcrumb, menu search, shared dropdown portal, modal wrapper, table sort helper, KPI ribbon, empty/loading/error components.
- Typed service layer (`services/*.service.*`) preserving exact API payloads and throwing real errors (zero silent mock fallback).
- Pre-paint dark mode bootstrap script preventing white flash.

### Step 3: Migrate Per Module (Single-Agent or Multi-Agent)

- **1-3 pages:** Migrate sequentially in one agent.
- **`>= 4` independent modules:** Follow [orchestration-modes.md](../../praxis-ui/references/orchestration-modes.md) (Phase 1 Lead locks Step 1 & Step 2; Phase 2 parallel workers own exclusive module directories).
- Apply real UX upgrades from `praxis-ui-visual` and `praxis-ui-components` while keeping 100% feature and payload parity.
- For server-side features that cannot run in a pure SPA (for example Laravel Blade `@csrf`, Excel backend export, or DomPDF official F4 print), keep or document the exact backend endpoint integration instead of faking it silently.

### Step 4: Parity Audit & Delivery Gate

Run an independent check (or Phase 3 Judge in multi-agent mode):

1. Cross-check every route, role, status transition, payload key, and native feature from Step 1 against the target app.
2. Run typecheck, production build, and `praxis-ui-gate` (including `contrast-check.py`, 6 dark-mode traps, zero em dash `U+2014`, zero mojibake, zero silent `catch {}`).
3. Record runtime click-through (`R-35`) or mark unverified items honestly with residual risk.
4. Present a concise before/after parity & UX upgrade checklist.

## 4. Red Flags in Stack Adaptation & Migration

- Assuming React/JSX patterns when the repo is Blade, Vue, Nuxt, SvelteKit, or Angular.
- Silently dropping backend features (notifications, exports, filters, role checks, F4 print) during a rewrite.
- Renaming `snake_case` API payload keys without updating the backend contract.
- Using `useEffect` in React or watchers in Vue to reset modal state instead of unmount reset (`if (!open) return null` / `v-if` + `key`).
- Putting `'use client'` at the root layout in Next.js or ignoring SSR safety (`window`/`document`) in Nuxt/SvelteKit.

---

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

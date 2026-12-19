---
name: praxis-ui-visual
description: Use when defining or fixing color palettes, Tailwind v4 tokens, typography, offline fonts, tabular numerals, border radii, shadows, custom scrollbars, dark mode parity, or WCAG AA contrast
---

# praxis-ui-visual

Visual system standards calibrated from real civic and data-dense web apps. Focuses on crisp hierarchy, verified WCAG AA contrast, offline-ready typography, and complete Light/Dark parity without decorative AI slop.

**REQUIRED SUB-SKILL:** Run `praxis-ui-gate` before final delivery (verify contrast with `scripts/contrast-check.py`).

## When to Use

- Building or revising CSS tokens (`@theme`, `:root`, `.dark`), typography, surface elevation, radius scales, or custom scrollbars.
- Fixing low-contrast text/buttons, inconsistent dark mode (login, pagination, charts, maps), or shifting numbers in tables.
- Replacing default blue-purple gradients, glowing cards, or excessive glassmorphism.

## Core Rules

1. **One calibrated solid primary (`>= 4.5:1` with white):** Keep brighter brand shades strictly for icons, borders, and focus rings. Never ship `#00923F` (`4.05:1`), `#219653` (`3.78:1`), or `#3B82F6` (`3.68:1`) as white-text solid buttons.
2. **Safe secondary & destructive floors:** Secondary/muted text must target `>= 5.0:1` on canvas and cards (avoid `#94A3B8` `2.56:1` and `#737373` on `#F5F5F5` `4.35:1`). Solid white-text destructive buttons must use `>= #B91C1C` (`6.47:1`), never `#EF4444` (`3.76:1`).
3. **Always run `contrast-check.py`:** Never report approximate `~` ratios from memory.
4. **Offline typography & `tabular-nums`:** Load fonts locally via `@fontsource*` (no external CDN for intranet/CSP apps). Apply `font-variant-numeric: tabular-nums` to tables, currency, percentages, KPI values, numbered codes, dates, and pagination.
5. **Measured radius hierarchy:** Modal `16px` > card/ribbon/dropdown/alert `12px` > button/select/navlink `8px` > text input `6px` > checkbox `5px`. Reserve `rounded-full` strictly for status badges, switches, and circular icon buttons.
6. **Two calibrated surface presets (`Solid Editorial` vs `Frosted Glossy Glass`):**
   - **Solid Editorial** (default for ultra-dense forms/tables): hairline `1px` borders, subtle functional shadows, and `backdrop-filter` blur restricted to 1-2 overlay elements (modal backdrop, sticky header).
   - **Frosted Glossy Glass** (for modern/executive dashboards or when explicitly requested): high-opacity frosted surfaces (`0.76-0.90`), `backdrop-filter: blur(14px-18px) saturate(140%-150%)`, crisp top specular edge (`inset 0 1px 0 rgba(255,255,255,0.9)` light / `0.07` dark), translucent white hairline border, calm 3-corner ambient canvas wash, single-hue glossy accent sheen, and verified WCAG AA contrast `>= 4.5:1`. Write a 1-line reason in `DESIGN.md` (`R-31`).
7. **Chromium-safe slim scrollbars:** Style data containers (`5px-6px` thumb, no OS arrow buttons) and wrap `scrollbar-width: thin` inside `@supports not selector(::-webkit-scrollbar)` so Chromium does not ignore `::-webkit-scrollbar`.
8. **Full dark-mode parity (when enabled):** Add an inline anti-flash script in `<head>`, support `login`, dim `disabled` pagination buttons, re-read CSS tokens into ECharts via `MutationObserver`, and sync MapLibre/Leaflet layers and popups.
9. **Polish details:** Override browser autofill backgrounds, match `::selection` and `caret-color` to brand accent, and wrap animations/smooth-scroll in `prefers-reduced-motion: reduce`.

## References & Runnable Example

- Verified brand palettes, Charcoal Dimmed dark mode, & banned failing hexes: [palette-recipes.md](./references/palette-recipes.md)
- Font stack, surfaces, radius/shadow scale, scrollbars, & 4 dark-mode bugs to avoid: [typography-and-surfaces.md](./references/typography-and-surfaces.md)
- Drop-in Tailwind v4 token stylesheet: [tokens-tailwind-v4.css](./examples/tokens-tailwind-v4.css)

## Rationalization Table

| Excuse | Reality |
|---|---|
| "`#64748B` is probably AA." | On `#F8FAFC` it is `4.55:1` (razor thin). Verify every pair with `contrast-check.py`; prefer `#475569` (`7.03:1`). |
| "Skip dark mode on login and default ECharts colors." | Partial dark mode creates blinding flashes and unreadable axes. Sync login, disabled states, charts, and maps together. |
| "Just put `scrollbar-width: thin` next to `::-webkit-scrollbar`." | Chromium 121+ drops `::-webkit-scrollbar` when both are declared unguarded. Always guard with `@supports not`. |
| "Google Fonts CDN is simpler." | Intranet and strict CSP environments fail/hang on external fonts. Bundle `@fontsource*` locally. |

## Red Flags

- Approximate ratios (`~4.7:1`) without running `contrast-check.py`.
- All elements set to `rounded-full`, or muddy AI glassmorphism slop (alpha `< 0.65`, neon/purple glow, 3D orbs, no top specular edge, or unreadable input borders).
- Missing inline `<head>` theme init when shipping a dark-mode toggle.
- Hardcoded dark/light text colors inside map popups or chart configs.

---

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

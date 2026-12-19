# Paket Skill `praxis-ui` (`skills/`)

**Maintained by:** `VinTheGreat | Dialius` | [github.com/Dialius](https://github.com/Dialius/)

Folder ini berisi 6 skill siap pakai dalam struktur **flat namespace** (kompatibel dengan Antigravity, Claude Code, Codex, dan Cursor). Seluruh skill sudah melewati siklus uji TDD RED-GREEN-REFACTOR di `../evals/scenarios/`.

## Daftar 6 Skill (Dual-Invocation)

1. **`praxis-ui/`** (Sekali mention adaptif): membaca konteks tugas & trigger natural, memilih Mode A / B / C / Audit After, **Reference-Guided Overlay** (screenshot, URL, repo, dokumen desain), serta topologi **Single-Agent vs Multi-Agent**, lalu memuat hanya sub-skill yang relevan.
2. **`praxis-ui-visual/`**: kalibrasi warna WCAG AA, tipografi offline, `tabular-nums`, hirarki radius, 2 preset permukaan resmi (**Solid Editorial** & **Frosted Glossy Glass**), scrollbar `5px` aman Chromium, dan paritas mode gelap.
3. **`praxis-ui-components/`**: shell adaptif, sidebar ergonomis, breadcrumb, auto-search menu (`>= 10`) & dropdown buka ke bawah (`>= 6`), KPI `.pita-metrik`, tabel padat, fitur Sort standar, form/modal/konfirmasi, dan micro-details.
4. **`praxis-ui-flow/`**: Mode A Logic-Locked, paritas Mode C rewrite, proteksi cetak F4/A4 landscape, adaptive multi-role shell, progressive feature gating, state machine `draft -> submitted -> verified -> published`, anti silent fallback, dan protokol click-through `R-35`.
5. **`praxis-ui-code/`**: pola kode bersih & adaptasi lintas framework (Blade+Alpine, Inertia+Vue 3, React+Vite+TS, Next.js, Nuxt, SvelteKit, Angular, Vanilla), protokol migrasi **Mode C**, safe POST submit, tanggal lokal, CSV BOM + formula-injection guard, `stop-slop`, dan `antislop-code`.
6. **`praxis-ui-gate/`**: gerbang anti-slop terpadu (4 blok Delivery Gate, `antislop-copywriting`, `antislop-human`, `antislop-layoutmobile`, `antislop-code`, `stop-slop`, resolusi konflik, dan `scripts/contrast-check.py`).

## Contoh Pemakaian

- **Sekali mention:** *"Redesign halaman tabel usulan ini pakai `praxis-ui`, jangan ubah backend."*
- **Rewrite lintas framework + Multi-Agent:** *"Rewrite aplikasi Laravel Blade ini ke React + TypeScript pakai tim multi-agent dengan `praxis-ui`."*
- **Berbasis referensi (screenshot/URL/repo):** *"Redesign atau rewrite halaman ini berdasarkan screenshot referensi pakai `praxis-ui`, pertahankan seluruh fitur asli."*
- **Spesifik satu aspek:** *"Cek kontras dan rapikan token dark mode pakai `praxis-ui-visual`."* atau *"Audit halaman ini pakai `praxis-ui-gate`."*

## Instalasi

```bash
# Universal (npx skills)
npx skills add Dialius/praxis-ui -g

# Antigravity Plugin
agy plugin install https://github.com/Dialius/praxis-ui
```

Atau salin manual seluruh folder `praxis-ui*` dari direktori ini ke `.agents/skills/` (proyek) atau `~/.agents/skills/` (global).

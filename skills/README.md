# Paket Skill `praxis-ui` (`skills/`)

**Maintained by:** `VinTheGreat | Dialius` | [github.com/Dialius](https://github.com/Dialius/)

Folder ini berisi 6 skill siap pakai dalam struktur **flat namespace** (kompatibel dengan Antigravity, Claude Code, Codex, dan Cursor). Seluruh skill sudah melewati siklus uji TDD RED-GREEN-REFACTOR di `../evals/scenarios/`.

## Daftar 6 Skill (Dual-Invocation)

1. **`praxis-ui/`** (Sekali mention adaptif): membaca konteks tugas, memilih Mode A / Mode B / Audit After, lalu memuat hanya sub-skill yang relevan.
2. **`praxis-ui-visual/`**: kalibrasi warna WCAG AA, tipografi offline, `tabular-nums`, hirarki radius, scrollbar `5px` aman Chromium, dan paritas mode gelap.
3. **`praxis-ui-components/`**: shell adaptif, sidebar ergonomis, breadcrumb, auto-search menu (`>= 10`) & dropdown buka ke bawah (`>= 6`), KPI `.pita-metrik`, tabel padat, fitur Sort standar, form/modal/konfirmasi, dan micro-details.
4. **`praxis-ui-flow/`**: Mode A Logic-Locked, proteksi cetak F4/A4 landscape, adaptive multi-role shell, progressive feature gating, state machine `draft -> submitted -> verified -> published`, anti silent fallback, dan protokol click-through `R-35`.
5. **`praxis-ui-code/`**: pola kode bersih lintas stack (Blade+Alpine+`ui.js`, Inertia+Vue 3, React+Vite+TS modular), safe POST submit, tanggal lokal, CSV BOM + formula-injection guard, `stop-slop`, dan `antislop-code`.
6. **`praxis-ui-gate/`**: gerbang anti-slop terpadu (4 blok Delivery Gate, `antislop-copywriting`, `antislop-human`, `antislop-layoutmobile`, `antislop-code`, `stop-slop`, resolusi konflik, dan `scripts/contrast-check.py`).

## Contoh Pemakaian

- **Sekali mention:** *"Redesign halaman tabel usulan ini pakai `praxis-ui`, jangan ubah backend."*
- **Spesifik satu aspek:** *"Cek kontras dan rapikan token dark mode pakai `praxis-ui-visual`."* atau *"Audit halaman ini pakai `praxis-ui-gate`."*

## Instalasi

```bash
# Universal (npx skills)
npx skills add Dialius/praxis-ui -g

# Antigravity Plugin
agy plugin install https://github.com/Dialius/praxis-ui
```

Atau salin manual seluruh folder `praxis-ui*` dari direktori ini ke `.agents/skills/` (proyek) atau `~/.agents/skills/` (global).

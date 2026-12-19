# Praxis UI

**Maintained by:** `VinTheGreat | Dialius` | [github.com/Dialius](https://github.com/Dialius/)  
**Repository:** [github.com/Dialius/praxis-ui](https://github.com/Dialius/praxis-ui)

Paket **6 skill modular** untuk agent coding (Antigravity, Claude Code, Codex, dan Cursor) yang berfokus pada desain UI/UX yang bersih, aksesibilitas terukur (WCAG AA), arsitektur alur aplikasi multi-peran, penulisan kode frontend lintas stack, serta gerbang anti-slop terpadu.

## Model Dual-Invocation

- **Sekali mention (adaptif):** cukup sebut **`praxis-ui`** satu kali (atau trigger natural seperti *"redesign dari referensi"*, *"rewrite ke React/Vue/Next/Nuxt"*, *"rapikan UI/UX"*, *"alur web"*, *"glossy/glass dashboard"*, atau *"anti slop"*). Agent otomatis memilih mode kerja (Mode A Logic-Locked Redesign, Mode B Build/Full Flow + UI, Mode C Cross-Framework Rewrite/Migration, atau Mode After Audit), **Reference-Guided Overlay** (bila Anda melampirkan screenshot, URL, repo, atau dokumen desain), serta topologi eksekusi (**Single-Agent** default untuk 1-3 halaman atau **Multi-Agent** 3 fase untuk `>= 4` modul/rewrite penuh), lalu memuat hanya sub-skill yang dibutuhkan agar hemat token.
- **Mention spesifik per bagian:** panggil langsung **`praxis-ui-visual`**, **`praxis-ui-components`**, **`praxis-ui-flow`**, **`praxis-ui-code`**, atau **`praxis-ui-gate`**.

## Instalasi Cepat

### 1. Universal (`npx skills`)
```bash
# Global untuk semua proyek
npx skills add Dialius/praxis-ui -g

# Atau hanya untuk proyek saat ini
npx skills add Dialius/praxis-ui -p
```

### 2. Antigravity Plugin
```bash
agy plugin install https://github.com/Dialius/praxis-ui
```

### 3. Claude Code Plugin Marketplace
```bash
/plugin marketplace add Dialius/praxis-ui
/plugin install praxis-ui@praxis-ui
```

### 4. Manual (Clone & Salin)

**Windows PowerShell:**
```powershell
git clone https://github.com/Dialius/praxis-ui.git
Copy-Item -Recurse -Force '.\praxis-ui\skills\praxis-ui*' "$env:USERPROFILE\.agents\skills\"
# Atau ke proyek tertentu:
# Copy-Item -Recurse -Force '.\praxis-ui\skills\praxis-ui*' '<root-proyek>\.agents\skills\'
```

**macOS / Linux:**
```bash
git clone https://github.com/Dialius/praxis-ui.git
cp -r praxis-ui/skills/praxis-ui* ~/.agents/skills/
# Atau ke proyek tertentu:
# cp -r praxis-ui/skills/praxis-ui* <root-proyek>/.agents/skills/
```

> **Catatan:** Agent memuat daftar skill di awal sesi. Setelah instalasi, mulai sesi chat baru agar `praxis-ui` dan kelima sub-skill langsung terdeteksi.

## Daftar 6 Skill

| Skill | Cakupan Utama |
|---|---|
| **`praxis-ui`** | Router adaptif sekali mention (Mode A / B / C / Audit After), alur **Reference-Guided** (screenshot, URL, repo, dokumen desain), progressive disclosure, trigger natural, serta protokol **Single-Agent vs Multi-Agent**. |
| **`praxis-ui-visual`** | Kalibrasi warna WCAG AA, font offline (`@fontsource*`), `tabular-nums`, hirarki radius, 2 preset permukaan resmi (**Solid Editorial** & **Frosted Glossy Glass**), scrollbar `5px` aman Chromium, dan paritas dark mode (termasuk login, chart, dan peta). |
| **`praxis-ui-components`** | Shell adaptif, sidebar ergonomis, **breadcrumb** level 2+, **auto-search menu** (`>= 10` item / `>= 2` grup) & **dropdown buka ke bawah** (`>= 6` opsi), KPI `.pita-metrik`, tabel editorial, **fitur sort standar**, form/modal/konfirmasi, dan micro-details. |
| **`praxis-ui-flow`** | Mode A Logic-Locked, paritas Mode C rewrite, proteksi cetak resmi F4 / A4 landscape, adaptive multi-role shell, progressive feature gating, state machine `draft -> submitted -> verified -> published`, anti silent fallback, dan protokol click-through `R-35`. |
| **`praxis-ui-code`** | Pola kode bersih & adaptasi lintas framework (**Blade+Alpine, Inertia+Vue 3, React+Vite+TS, Next.js, Nuxt, SvelteKit, Angular, Vanilla**), protokol migrasi **Mode C**, safe POST submit, tanggal lokal, CSV BOM + formula-injection guard, `stop-slop`, dan `antislop-code`. |
| **`praxis-ui-gate`** | 4 blok Delivery Gate anti-slop terpadu (copywriting, larangan em dash, human/WCAG, mobile, kebersihan komentar, resolusi konflik) beserta script `scripts/contrast-check.py`. |

## Contoh Prompt

- **Sekali mention (Mode A):** *"Redesign halaman tabel usulan ini pakai `praxis-ui`, jangan ubah logika backend."*
- **Sekali mention (Mode B):** *"Bangun modul pengajuan dan verifikasi multi-peran baru pakai `praxis-ui`."*
- **Sekali mention (Mode C + Multi-Agent):** *"Rewrite aplikasi Laravel Blade 12 halaman ini ke React + TypeScript + Tailwind v4 pakai tim multi-agent dengan `praxis-ui`."*
- **Berbasis referensi (screenshot/URL/repo):** *"Redesign dan rewrite dashboard ini ke Next.js berdasarkan screenshot referensi yang saya lampirkan pakai `praxis-ui`, jaga seluruh fitur bawaan."*
- **Spesifik visual:** *"Kalibrasi palet dan rapikan dark mode dashboard ini pakai `praxis-ui-visual`."*
- **Spesifik audit:** *"Audit halaman ini terhadap WCAG AA dan pola AI slop pakai `praxis-ui-gate`."*

## Struktur Repositori

```text
praxis-ui/
├── plugin.json                     # Manifest plugin native Antigravity
├── .claude-plugin/
│   ├── plugin.json                 # Manifest kompatibilitas Claude Code / Codex / Cursor
│   └── marketplace.json            # Konfigurasi marketplace plugin
├── skills/
│   ├── praxis-ui/
│   ├── praxis-ui-visual/
│   ├── praxis-ui-components/
│   ├── praxis-ui-flow/
│   ├── praxis-ui-code/
│   └── praxis-ui-gate/
│       └── scripts/
│           └── contrast-check.py   # Verifikasi matematis kontras WCAG 2.x
├── evals/
│   └── scenarios/                  # Skenario & catatan uji TDD RED-GREEN-REFACTOR
├── scripts/
│   └── contrast-check.py
├── LICENSE                         # Lisensi MIT
└── README.md
```

## Lisensi

Dirilis di bawah lisensi [MIT](./LICENSE). Copyright (c) 2026 `VinTheGreat | Dialius` ([github.com/Dialius](https://github.com/Dialius/)).

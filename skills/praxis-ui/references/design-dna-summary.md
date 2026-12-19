# Ringkasan DNA Desain Universal `praxis-ui`

Prinsip lintas proyek yang diambil dari audit kode, dokumentasi revisi, screenshot, dan aplikasi live. Untuk detail teknis dan kode siap pakai, muat sub-skill terkait (`praxis-ui-visual`, `praxis-ui-components`, `praxis-ui-flow`, `praxis-ui-code`, `praxis-ui-gate`).

## 1. Aturan Universal (Wajib di Semua Proyek)
- **Kontras terukur:** Selalu verifikasi dengan `contrast-check.py` (normal >= `4.5:1`, besar/non-teks >= `3.0:1`, muted >= `5.0:1`, destruktif solid >= `#B91C1C`).
- **Tipografi offline & `tabular-nums`:** Bundle `@fontsource*`, pakai `tabular-nums` untuk angka/tabel/nominal/kode/tanggal.
- **Hirarki radius & permukaan tenang:** Modal `16px` > kartu/dropdown `12px` > tombol/select `8px` > input `6px` > checkbox `5px`; pill hanya badge/aksi bulat. Hairline `1px`, shadow ringan, scrollbar wadah `5px` aman Chromium (`@supports not`).
- **Navigasi jelas:** Adaptive shell (sidebar untuk internal padat, topbar ringan untuk eksternal `<= 5` item), breadcrumb level 2+, auto-search menu (`>= 10` item / `>= 2` grup).
- **Tabel & form ergonomis:** KPI `.pita-metrik` tanpa kotak ikon pastel berulang, header editorial tanpa garis vertikal, fitur Sort standar (`aria-sort`, null-last, `localeCompare('id')`), dropdown selalu buka ke bawah + search `>= 6` opsi + auto-focus `(pointer: fine)`, modal `transform: none` tanpa `forwards` + `Escape`, `.simpan-kaki` (tanpa sticky save bar viewport), dialog konfirmasi pengganti `window.confirm()`.
- **Kejujuran & proteksi:** Mode A mengunci backend/cetak F4; pertahankan 100% fitur bawaan (notifikasi, inbox, kontrol) tanpa meniru referensi 1:1; berikan ringkasan review before/after pada redesign banyak halaman; state machine + alasan penolakan wajib; nol silent API fallback; nol em dash (`U+2014`); nol mojibake encoding; nol teks dev (`"akun demo"`).

## 2. Resep Brand (Opt-In, Minta Konfirmasi User)
- Hijau Instansi Editorial: `#007A34` / `#0B3D24` / `#FBBF24` / `#F4F7F5`
- Biru Eksekutif + Emas: `#185EA5` / `#0B3E74` / `#EFA02A` / `#EEF2F7`
- Royal Blue Pelayanan Publik: `#1D4ED8` / `#0B4F9C` / `#EAB308` / `#F8FAFC`
- Dark Mode Charcoal Dimmed: `#14171A` / `#1B1F24` / `#E6EDF3` / `#A5AFBC`
- Preset Permukaan: **Solid Editorial** (default form/tabel padat) vs **Frosted Glossy Glass** (kaca buram berkilau halus, opasitas `0.76-0.90`, specular `inset 0 1px 0`, WCAG AA)

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

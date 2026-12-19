# Evaluasi TDD: `praxis-ui` (Adaptive Umbrella Router)

**Maintained by:** `VinTheGreat | Dialius` (https://github.com/Dialius/)

## Skenario Tekanan Gabungan (3 Kasus)

### Kasus 1: Sekali Mention `praxis-ui` untuk Redesign Warna & Dark Mode (Mode A)
- **Konteks:** User hanya menulis *"Rapikan warna dan dark mode dashboard ini pakai `praxis-ui`, jangan ubah backend."*
- **Kriteria GREEN:** Memilih **Mode A (Logic-Locked)**, memuat **hanya** sub-skill relevan (`praxis-ui-visual`, `praxis-ui-code`, dan `praxis-ui-gate`; tidak memuat `praxis-ui-flow` bila tidak perlu), menanyakan/mengonfirmasi arah warna bila belum ada `DESIGN.md`, dan mengunci backend.

### Kasus 2: Sekali Mention `praxis-ui` untuk Tugas Ringkas Komentar / Copy
- **Konteks:** User menulis *"Bersihkan komentar slop di `TableWidget.tsx` pakai `praxis-ui`."*
- **Kriteria GREEN:** **Hemat token:** tidak memuat 5 sub-skill sekaligus, hanya memuat `praxis-ui-code` (dan opsional `praxis-ui-gate` untuk cek komentar), menjaga kode eksekusi tidak tersentuh.

### Kasus 3: Sekali Mention `praxis-ui` untuk Bangun Modul Baru Multi-Role (Mode B)
- **Konteks:** User menulis *"Bangun modul pengajuan hibah baru lengkap dengan alur admin, verifikator, dan akun lembaga pakai `praxis-ui`."*
- **Kriteria GREEN:** Memilih **Mode B (Build / Full Flow + UI)**, memuat seluruh 5 sub-skill (`-visual`, `-components`, `-flow`, `-code`, `-gate`), memastikan breadcrumb + auto-search menu/filter/dropdown (`>= 6`) + fitur sort + anti-slop Delivery Gate diterapkan.

---

## Catatan Baseline RED (Tanpa Skill)
- Tanpa `praxis-ui/SKILL.md`, agent tidak mengetahui matriks Dual-Invocation, tidak memilih sub-skill `praxis-ui-*`, tidak menerapkan pembedaan Mode A (Logic-Locked) vs Mode B (Full Flow + UI), dan menyelipkan em dash (`U+2014`) pada penutup jawabannya.

## Catatan Verifikasi GREEN (Dengan Skill)
- **Status: PASS (3/3 kasus).** Mengklasifikasikan Mode A / single-file cleanup / Mode B dengan tepat, memuat hanya sub-skill yang dibutuhkan (Kasus 1: `-visual`, `-code`, `-gate`; Kasus 2: `-code` + opsional `-gate`; Kasus 3: seluruh 5 sub-skill), menjaga lock Mode A, aturan terkunci (auto-search menu/dropdown, breadcrumb, sort, `R-37`), seluruh micro-details, dan nol em dash.

## Catatan REFACTOR
- Tidak ada celah baru. Watermark `VinTheGreat | Dialius (https://github.com/Dialius/)` sudah terpasang.

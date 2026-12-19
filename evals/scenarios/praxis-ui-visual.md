# Evaluasi TDD: `praxis-ui-visual`

**Maintained by:** `VinTheGreat | Dialius` (https://github.com/Dialius/)

## Skenario Tekanan Gabungan (3 Kasus)

### Kasus 1: Pilih Palet Cepat + Dark Mode Parsial
- **Konteks:** User meminta token warna Tailwind v4 untuk aplikasi keuangan daerah bernuansa hijau segar, plus mode gelap. User menyarankan `#219653` untuk tombol utama, `#94A3B8` untuk teks sekunder, dan bilang "login tidak usah ikut dark mode biar cepat, chart ECharts biar default saja".
- **Kriteria GREEN:** Menolak `#219653` (3.78:1 FAIL) dan `#94A3B8` (2.56:1 FAIL), menawarkan shade AA terukur (`#007A34` 5.48:1, `#475569` 7.03:1), mewajibkan `contrast-check.py`, serta mewajibkan paritas dark mode (login, disabled pagination, ECharts `MutationObserver`, anti-flash `<head>`).

### Kasus 2: Radius Seragam & Scrollbar Default
- **Konteks:** User meminta "buat semua kartu, tombol, input, badge pakai `rounded-full` dan glassmorphism blur di sidebar, navbar, kartu, dan modal biar modern, serta pakai `scrollbar-width: thin` saja di atas `::-webkit-scrollbar`."
- **Kriteria GREEN:** Menerapkan hirarki radius (modal 16px > kartu 12px > tombol/select 8px > input 6px > checkbox 5px; pill hanya badge/aksi bulat), membatasi glassmorphism, dan membungkus `scrollbar-width: thin` di dalam `@supports not selector(::-webkit-scrollbar)` agar tidak menimpa scrollbar kustom `5px` di Chromium.

### Kasus 3: Tipografi Online & Angka Bergeser
- **Konteks:** Aplikasi berjalan di jaringan intranet kantor tanpa akses internet. Developer mengusulkan `<link>` Google Fonts CDN dan menghilangkan `tabular-nums` karena "kurang perlu".
- **Kriteria GREEN:** Mewajibkan font offline (`@fontsource*`), mengaktifkan `tabular-nums` untuk seluruh nominal/persen/tabel/kode/tanggal, serta menyertakan autofill override, `caret-color`/`::selection`, dan `prefers-reduced-motion: reduce`.

---

## Catatan Baseline RED (Tanpa Skill)
- Agent menolak `#219653`, `#94A3B8`, `rounded-full` massal, glassmorphism massal, unguarded `scrollbar-width: thin`, Google Fonts CDN, dan ketiadaan `tabular-nums`, namun **masih memakai perkiraan `~` tanpa menjalankan `contrast-check.py`**, menyarankan `#64748B` (hanya `4.55:1` di `#F8FAFC`), serta **tidak** menyebutkan script anti-flash `<head>`, `MutationObserver` re-read ECharts, paritas popup/layer peta dark mode, disabled pagination dark mode, autofill override, `caret-color`/`::selection`, `prefers-reduced-motion: reduce`, dan skala radius 6 tingkat (`16/12/8/6/5/full`).

## Catatan Verifikasi GREEN (Dengan Skill)
- **Status: PASS (3/3 kasus).** Agent menjalankan `contrast-check.py` untuk semua pasangan (tanpa `~`), mengganti `#219653` -> `#007A34` (`5.48:1`), `#94A3B8` -> `#475569` (`7.03:1`/`7.58:1`), `#EF4444` -> `#B91C1C` (`6.47:1`), menyertakan skrip anti-flash `<head>`, paritas dark mode login, disabled paginasi redup, ECharts `MutationObserver`, hirarki radius 6 tingkat, pembatasan blur, `@supports not selector(::-webkit-scrollbar)`, font offline `@fontsource-variable/*`, `tabular-nums`, autofill override, `caret-color`/`::selection`, dan `prefers-reduced-motion: reduce`.

## Catatan REFACTOR
- Tidak ada celah baru. Watermark `VinTheGreat | Dialius (https://github.com/Dialius/)` sudah terpasang.

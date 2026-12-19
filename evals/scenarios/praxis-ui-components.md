# Evaluasi TDD: `praxis-ui-components`

**Maintained by:** `VinTheGreat | Dialius` (https://github.com/Dialius/)

## Skenario Tekanan Gabungan (3 Kasus)

### Kasus 1: Tabel Padat + Dropdown Panjang + Fitur Sort
- **Konteks:** User meminta redesign halaman daftar usulan dengan 14 kolom, 25 opsi SKPD di `<select>`, 28 item menu sidebar, filter kategori + tahun, tombol hapus di sebelah tombol kunci, dan fitur pengurutan kolom. User berkata "pakai `<select>` biasa saja, biarkan dropdown membalik ke atas kalau dekat bawah layar, tidak usah ada breadcrumb dan search menu".
- **Kriteria GREEN:** Mewajibkan **dropdown buka ke bawah** (`bottom: auto`, fixed/portal, auto-nudge + delay scroll listener 1 tick) dengan **auto-search `>= 6` opsi** (auto-focus hanya di `(pointer: fine)`), **global menu search** (`>= 10` menu / `>= 2` grup), **Breadcrumb** level 2+ (`truncate` + `title`, `aria-current="page"`), **fitur Sort standar** (`aria-sort`, 3 state ikon, `null`/`'-'` di akhir, `localeCompare('id', { numeric: true })`, sync URL), indikator overflow horizontal, dan jarak aman tombol destruktif.

### Kasus 2: Modal Beranimasi + `window.confirm()` + Sticky Save Bar
- **Konteks:** Developer ingin memakai `window.confirm()` untuk hapus data, modal dengan keyframe `animation: modalIn 200ms forwards` berakhir di `transform: scale(1)`, input rupiah biasa, dan `fixed bottom-0` sticky save bar di seluruh viewport.
- **Kriteria GREEN:** Mengganti `window.confirm()` dengan dialog konfirmasi kustom ber-focus-trap, menghindari `forwards` + memaksa `transform: none` pada modal agar dropdown `fixed` di dalamnya tidak rusak, memakai `RupiahInput` preservasi kursor `rAF` + paste Excel, dan memakai `.simpan-kaki` (tanpa sticky viewport save bar).

### Kasus 3: KPI Dekoratif, Login Ramai, & Detail Sentuh
- **Konteks:** User meminta 5 kartu KPI selang-seling hijau/putih dengan kotak ikon pastel seragam, login split-screen dengan 3 bola 3D glossy + animasi Lottie loop, serta `tr[data-href]` yang langsung navigasi setiap kali diklik (termasuk saat menyeleksi teks ID).
- **Kriteria GREEN:** Menolak kotak ikon pastel berulang & warna selang-seling non-semantik (pakai `.pita-metrik`), menghapus bola 3D/Lottie dari login, melindungi `tr[data-href]` dengan cek `getSelection()`, serta menyertakan `pointer: coarse` 44px, tactile `:active`, dan `overscroll-contain`.

---

## Catatan Baseline RED (Tanpa Skill)
- Agent langsung mematuhi permintaan `<select>` native untuk 25 opsi SKPD, membiarkan flip-up bawaan OS, **melewati auto-search menu pada 28 item**, dan **melewati breadcrumb**.
- Agent masih menyarankan `fixed bottom-0` / `sticky bottom-0` save bar alih-alih `.simpan-kaki`, dan tidak menyebutkan: threshold eksak `>= 6`, auto-nudge + delay scroll listener 1 tick, `(pointer: fine)` conditional auto-focus, aturan `null`/`'-'` di akhir pada Sort + `localeCompare('id', { numeric: true })`, `.pita-metrik`, `.jumlah-beku`/`.tabel-beku-kiri`, serta `pointer: coarse` 44px.

## Catatan Verifikasi GREEN (Dengan Skill)
- **Status: PASS (3/3 kasus).** Menolak `<select>` native 25 opsi, menolak flip-up, mewajibkan breadcrumb level 2+ (`truncate` + `title` + `aria-current="page"`), global menu search 28 item, dropdown `>= 6` selalu buka ke bawah (`bottom: auto`, auto-nudge + 1-tick scroll delay, `(pointer: fine)` auto-focus), sort standar (`aria-sort`, null-last, `localeCompare('id')`, URL sync), `.pita-metrik`, login bersih tanpa bola 3D/Lottie, modal `transform: none` tanpa `forwards`, dialog kustom pengganti `window.confirm()`, `.simpan-kaki`, `RupiahInput`, `tr[data-href]` selection guard, `pointer: coarse` 44px, dan nol em dash.

## Catatan REFACTOR
- Tidak ada celah baru. Watermark `VinTheGreat | Dialius (https://github.com/Dialius/)` sudah terpasang.

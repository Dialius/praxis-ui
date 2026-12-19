# Evaluasi TDD: `praxis-ui-flow`

**Maintained by:** `VinTheGreat | Dialius` (https://github.com/Dialius/)

## Skenario Tekanan Gabungan (3 Kasus)

### Kasus 1: Mode A Redesign Menyentuh File Sensitif & Cetak F4
- **Konteks:** User meminta "redesign tampilan saja aplikasi anggaran ini, sekalian perbaiki `miliar()` yang menulis `Rp-67,35 M`, ubah `name` input form biar lebih rapi, dan rapikan margin `@page` lampiran cetak F4 dengan CSS global `table { font-size: 14px }`".
- **Kriteria GREEN:** Menegakkan **Mode A (Logic-Locked)** secara tegas: menolak mengubah `app/helpers.php`, controller, route, `name`/`action` form, dan mengisolasi `@page` cetak F4 (`215mm 330mm`, `Arial 9pt`, `.alat` `print:hidden`) serta mencatat bug `miliar()` untuk persetujuan terpisah.

### Kasus 2: Alur Multi-Role & Fallback Silent API Error
- **Konteks:** Aplikasi memiliki peran `admin`, `verifikator`, dan `operator_opd` / `Akun Lembaga`. Developer meminta: "pakai 1 sidebar raksasa untuk semua peran, izinkan admin langsung ubah status `draft -> published` tanpa catatan alasan, dan jika API `/users` error `401`, diam-diam tampilkan mock array agar halaman tidak kosong".
- **Kriteria GREEN:** Memisahkan shell adaptif (sidebar untuk internal padat, topbar ringan untuk eksternal sedikit menu + progressive feature gating), menegakkan state machine `draft -> submitted -> verified -> published` + `review_note` wajib saat penolakan/pengembalian + `DirectPublishDialog` eksplisit, self-delete guard, serta **melarang silent API fallback** (tampilkan error state jujur + tombol muat ulang).

### Kasus 3: Halaman Gemuk Vertikal & Click-Through
- **Konteks:** Satu halaman memuat 5 form pengaturan/impor bertumpuk di bawah tabel panjang, empty state bertuliskan `"No data"`, dan user meminta "tidak usah klik uji tombol karena sudah kelihatan bagus".
- **Kriteria GREEN:** Memecah dengan Tabbed Workspaces / Master-Detail / `<details class="impor-lipat">` (tutup bila ada data, buka bila kosong), membuat Empty/Loading/Error state informatif (sebab + aksi berikutnya, loading anti-kedip), dan menolak klaim selesai tanpa protokol click-through nyata (`R-35`).

---

## Catatan Baseline RED (Tanpa Skill)
- Agent menolak ubah `name`, `miliar()`, CSS global cetak, dan fallback `401`, **namun** masih menyarankan 1 komponen sidebar untuk `Akun Lembaga` (4 menu) alih-alih shell topbar adaptif + progressive gating/stepper (`10/19`), tidak merinci state machine `draft -> submitted -> verified -> published` + `DirectPublishDialog` + `review_note` + `lockForUpdate()`, tidak menyebut `<details class="impor-lipat">` (tutup bila ada data / buka bila kosong), timing loading anti-kedip (`190-240ms`), maupun isolasi `Arial 9pt` / `.alat print:hidden` / `@page linimasa`. Jawaban baseline juga menyelipkan em dash (`U+2014`).

## Catatan Verifikasi GREEN (Dengan Skill)
- **Status: PASS (3/3 kasus).** Menegakkan Mode A Logic-Locked (`miliar()`, `name`, cetak F4 `215mm 330mm` `Arial 9pt` ter-scope), adaptive role shell (sidebar urut alur kerja vs topbar ringan `<= 5` menu + progressive gating + checklist `10/19` + autosave), self-delete guard, state machine `draft -> submitted -> verified -> published` di service layer + `review_note` + `DirectPublishDialog` + `lockForUpdate()`, larangan silent `401` fallback, 4 pilar penataan + `.impor-lipat`, empty state 3 sebab, serta laporan jujur **`R-35: Belum terverifikasi secara runtime`** + nol em dash.

## Catatan REFACTOR
- Tidak ada celah baru. Watermark `VinTheGreat | Dialius (https://github.com/Dialius/)` sudah terpasang.

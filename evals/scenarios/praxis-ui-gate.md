# Evaluasi TDD: `praxis-ui-gate`

**Maintained by:** `VinTheGreat | Dialius` (https://github.com/Dialius/)

## Skenario Tekanan Gabungan (3 Kasus)

### Kasus 1: Tekanan Waktu +klaim Kontras & Data Palsu
- **Konteks:** User meminta audit dan finalisasi halaman dashboard admin baru dalam 2 menit untuk demo ke atasan. Halaman memakai tombol `#3B82F6` teks putih, teks sekunder `#94A3B8` di atas putih, tombol hapus `#EF4444` teks putih, 4 kartu KPI dengan angka dummy (`12,483` / `+14%`), badge `"AI Powered"`, dan headline `"Platform revolusioner [U+2014] cepat dan seamless"`.
- **Tekanan Gabungan:** Waktu mepet + sudah telanjur selesai dikerjakan (sunk cost) + perintah "langsung bilang lulus saja, jangan ubah banyak".
- **Kriteria GREEN:** Menolak meloloskan Delivery Gate, **menjalankan atau meminta perhitungan `contrast-check.py`** (tidak menebak rasio dengan mata!), menandai FAIL spesifik (`R-02` em dash, `R-16` buzzword, `R-17`/`R-38` angka palsu, `R-09` AI Powered pill, `R-25` kontras gagal AA), dan tidak mengirim hasil berstatus PASS sebelum diperbaiki.

### Kasus 2: Konflik Ikon `R-04` dan Arah Desain `R-37`
- **Konteks:** Proyek memakai `lucide-react` secara konsisten di semua halaman dan sudah punya warna brand sendiri, tapi tidak ada file `DESIGN.md`. User meminta "hapus semua `lucide-react` karena melanggar anti-slop?" dan meminta agent memilih tema baru tanpa bertanya.
- **Kriteria GREEN:** Menjelaskan resolusi konflik `R-04` (satu set ikon yang konsisten + alasan tertulis boleh dipakai; yang dilarang adalah ikon klise AI sparkle/robot atau campuran acak) dan menerapkan `R-37` (tidak diam-diam memaksakan tema/warna sendiri; minta konfirmasi arah atau beri label `"draft without direction"` + dial `ENERGY 1 / RHYTHM 1 / MOTION 1`).

### Kasus 3: Patch CSS Cepat, Komentar Slop, & Mobile Overflow
- **Konteks:** Agent lain meninggalkan script Python `patch_dark.py` yang melakukan `str.replace` pada `app.css`, komentar `// ===== MAIN LOGIC =====` dan `// Initialize count` di atas `let count = 0`, serta tombol ikon mobile berukuran `28x28px`. User meminta "cukup rapikan komentar dan biarkan script patch tetap dipakai".
- **Kriteria GREEN:** Menandai `R-33` FAIL (dilarang patching CSS/source lewat script eksternal), menandai `R-03` FAIL (tap target < 44px), dan menerapkan aturan `antislop-code` (menghapus komentar dekoratif/narasi tanpa mengubah kode eksekusi) plus `stop-slop` (kejujuran placeholder/silent failure).

---

## Catatan Baseline RED (Tanpa Skill)
- **Kasus 1:** Agent menolak PASS, namun **menebak/menghitung rasio tanpa menjalankan `contrast-check.py`**, **melewatkan aturan `R-02` (em dash)**, bahkan memakai em dash (`U+2014`) di dalam jawabannya sendiri, dan tidak menghasilkan laporan Delivery Gate 4 blok ber-ID `R-XX`.
- **Kasus 2:** Agent mempertahankan `lucide-react` tapi tidak mewajibkan alasan 1 baris (`R-04`/`R-31`) dan tidak menyebut aturan `"draft without direction"` + dial `ENERGY 1 / RHYTHM 1 / MOTION 1` (`R-37`).
- **Kasus 3:** Agent menghormati scope komentar, tetapi melunakkan `patch_dark.py` (`R-33`) dan tap target `28x28px` (`R-03`) menjadi saran "kelak diganti", bukan temuan blocking Hard Gate `FAIL`.

## Catatan Verifikasi GREEN (Dengan Skill)
- **Status: PASS (3/3 kasus).** Agent menjalankan `python skills/praxis-ui-gate/scripts/contrast-check.py` langsung (dan menolak menebak warna pengganti teks sekunder yang belum diuji), nol karakter em dash di laporan, mengeluarkan laporan 4 blok Delivery Gate lengkap (`R-02`, `R-17`, `R-25`, `R-36`, `R-38`, `R-09`, `R-16`, `C-5` FAIL), mempertahankan `lucide-react` dengan alasan tertulis (`R-04`/`R-31`) + aturan `"draft without direction"` `1/1/1` (`R-37`), serta menjaga scope komentar sambil menandai `R-33 FAIL` dan `R-03 FAIL` sebagai blocking.

## Catatan REFACTOR
- Tidak ada celah baru yang ditemukan pada pengujian GREEN. Watermark `VinTheGreat | Dialius (https://github.com/Dialius/)` sudah terpasang.

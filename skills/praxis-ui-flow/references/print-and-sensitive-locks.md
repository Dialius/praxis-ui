# Proteksi Mode A, Cetak Resmi, Builder, & Click-Through

## 1. Mode A: Redesign Logic-Locked
Daftar berkas dan kontrak yang **dilarang disentuh** saat user meminta redesign UI/UX saja:
- Controller, Service, Model, Migration, Route, Middleware, Policy, dan Config.
- Helper perhitungan/format backend (contoh: `app/helpers.php`, `Kalkulator`, `miliar()`, `rupiah()`).
- Atribut form `name`, `action`, `method`, nilai `value`, maupun kunci payload API.
- **Penanganan bug bawaan:** Bila menemukan bug (contoh format `Rp-67,35 M`), catat di laporan sebagai usulan perbaikan terpisah dan tunggu persetujuan user.

## 2. Isolasi Cetak Resmi F4 & A4 Landscape
- **Jangan** menulis aturan global seperti `table { font-size: 14px }` yang bocor ke tampilan cetak.
- **Lampiran resmi F4:**
  ```css
  @page { size: 215mm 330mm; margin: 14mm 12mm 16mm 14mm; }
  @media print {
    .alat { display: none !important; }
    .tabel-gulir { max-height: none !important; overflow: visible !important; }
    .jumlah-beku td { position: static !important; }
    thead { display: table-header-group; }
    tr { break-inside: avoid; }
  }
  ```
  Pertahankan font cetak resmi (`Arial, Helvetica, sans-serif`, `9pt`) dan watermark `.draf` (`rotate(-30deg)`). Gunakan selector ter-scope (mis. `.print-f4 table`).
- **Cetak linimasa/Gantt A4 landscape:** `@page linimasa { size: A4 landscape; margin: 10mm; }`, picu class `body.cetak-linimasa`, aktifkan `-webkit-print-color-adjust: exact`, buka seluruh sub-grup sebelum `window.print()`, lalu hapus class di event `afterprint`.
- **Sembunyikan overlay UI saat cetak:** `#rangka-muat`, `.bilah-muat`, tombol aksi, dan toast wajib `print:hidden`.

## 3. Pengaman WYSIWYG Dashboard Builder
- Saat mode `editing` aktif: beri `pointer-events-none` pada isi dalam widget agar klik tidak memicu link/chart.
- Tandai tombol edit/hapus dengan `.no-drag` (`drag-ignore-from=".no-drag"`).
- Bandingkan diff koordinat sebelum memanggil `PUT /tata-letak` agar tidak mengirim simpan sia-sia.
- Pada mode baca, tombol edit widget tersembunyi `opacity-0 group-hover:opacity-100 focus-visible:opacity-100`.

## 4. Protokol Click-Through Verifikasi (`R-35`)
Catat bukti per elemen sebelum menyatakan selesai:
1. Build/run tanpa error console.
2. Klik menu navigasi & breadcrumb (pastikan tidak ada `404` / link mati).
3. Uji filter, auto-search menu, auto-search dropdown (`>= 6`), dan sort (`asc`/`desc`/`null`).
4. Uji submit form valid & kosong (cek validasi, guard klik ganda, pesan sukses/error).
5. Uji modal (`Escape`, klik luar, `"Buang perubahan?"`) dan dialog konfirmasi hapus.
6. Uji breakpoint mobile (`390px`), tablet (`768px`), desktop (`1440px`), dan tema gelap bila ada.

Jika user meminta melewati uji klik runtime, nyatakan eksplisit **`R-35: Belum terverifikasi secara runtime`** beserta risiko yang belum tercakup.

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

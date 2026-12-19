# Workspaces, Adaptive Multi-Role Shells, State Machine, & UI States

## 1. Empat Pilar Penataan Halaman Padat
1. **Tabbed Workspaces:** Pecah halaman gemuk menjadi tab kontekstual (`Rincian` vs `Rekap`, `Daftar` vs `Pengaturan`) sehingga data inti tampil di atas lipatan (*above the fold*).
2. **Master-Detail Split & Modal On-Demand:** Tugas kreasi jarang dipakai (`+ Buat versi`, `+ Tambah tahapan`, `+ Skenario`) dipindah ke modal bersih; entitas majemuk memakai split panel daftar-detail.
3. **Laci Lipat Kontekstual (`.impor-lipat`):** Bungkus panel impor/alat bantu dalam `<details>` yang **tertutup default** saat data sudah ada, dan **otomatis terbuka (`open`)** saat data kosong.
4. **Filter 2 Tingkat & Aksi Berjarak:** Filter primer tampil langsung; filter lanjutan & aksi massal berisiko (`Kosongkan`, `Isi dari baseline`) masuk ke panel lipat atau menu sekunder.
5. **Feature Preservation:** Saat menyelaraskan tampilan dengan referensi, **dilarang menghilangkan fitur bawaan aplikasi** (notifikasi, inbox, linimasa, filter, dan kontrol asli) serta jangan meniru referensi mentah 1:1.

## 2. Adaptive Multi-Role Shell & RBAC
- **Peran internal padat menu (Admin / Verifikator / Operator):** Persistent sidebar diurutkan mengikuti **urutan alur kerja dokumen** (bukan alfabet). Beri badge antrean angka **hanya** pada menu dengan tindakan tertunda nyata.
- **Peran eksternal ringan (`<= 5` menu, mis. Pemohon / Lembaga):** Gunakan topbar horizontal ringan disertai sub-bar identitas dan status akun.
- **Progressive Feature Gating:** Bila fitur terkunci prasyarat (mis. belum terverifikasi), jelaskan alasannya secara eksplisit (`"Pengajuan tersedia setelah akun terverifikasi"`). Sertakan:
  - Checklist kelengkapan berbobot (contoh: `10/19 isian lengkap`, `53%`).
  - Stepper vertikal tahapan akun.
  - Wizard multi-tab dengan progress bar per tab, indikator autosave (`"Seluruh perubahan sudah tersimpan"`), dan tombol pengajuan terkunci sampai `100%`.
- **Self-Delete Guard:** Sembunyikan atau nonaktifkan tombol hapus untuk akun yang sedang login (`user.id !== auth.user.id`).

## 3. Siklus Status Data (State Machine)
- **Transisi baku (ditegakkan di Service Layer, bukan UI saja):**
  `draft` (Draft) -> `submitted` (Diajukan) -> `verified` (Terverifikasi) -> `published` (Terbit).
- **Penolakan / Pengembalian (`returnToDraft`):** Boleh dari `submitted`, `verified`, atau `published` ke `draft`, **wajib** memakai dialog dengan alasan `review_note` non-kosong (submit terkunci bila kosong). Bersihkan timestamp tahap sesudahnya dan catat `Rejected` atau `Reverted` di riwayat.
- **Jalan Pintas Admin (`publishDirectly`):** Hanya bila bisnis mengizinkan, melalui **`DirectPublishDialog`** dengan banner peringatan amber dan catatan sumber wajib; tandai `published_directly=true` agar muncul di tab audit terpisah.
- **Konkurensi & Riwayat:** Kunci baris (`lockForUpdate()`), tolak edit langsung selain status `draft`, dan sediakan `HistoryDialog` (`old_value -> new_value`, `old_status -> new_status`, aktor, waktu, catatan).

## 4. State UI: Empty, Loading, & Error
- **Empty state kontekstual:** Bedakan 3 sebab:
  1. Pertama kali kosong: jelaskan cara mengisi + CTA (`"Impor data"` / `"+ Tambah"`).
  2. Hasil cari/filter nihil: jelaskan filter tidak cocok + CTA `"Reset filter"`.
  3. Antrean tugas kosong: konfirmasi tidak ada item menunggu tindakan.
- **Loading anti-kedip & skeleton sesuai halaman:** Debounce indikator `190-240ms`, durasi tampil minimum `240-320ms` agar tidak berkedip pada operasi cepat. Untuk perpindahan halaman berat, gunakan **skeleton berbentuk sesuai layout halaman** (beranda, tabel, linimasa, matriks, workspace), bukan satu kotak generik yang sama, plus bilah progres tipis `2.5px`, auto-timeout (`12000ms`), batal via `Escape`, dan pulih di `pageshow`.
- **Error jujur (anti silent failure):** Jika API mengembalikan `401`, redirect ke login atau tampilkan banner sesi berakhir. Jika `403`/`500`/network error, tampilkan pesan spesifik + tombol `Muat ulang`. **Dilarang** jatuh diam-diam ke data mock fallback. Sediakan halaman error khusus (`403`, `404`, `419`, `500`) dan `ErrorBoundary` untuk SPA.

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

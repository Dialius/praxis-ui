# Tipografi, Permukaan, Scrollbar, & Paritas Mode Gelap

## 1. Tipografi Offline-First
- Gunakan `@fontsource-variable/inter` (isi/tabel), `@fontsource-variable/plus-jakarta-sans` (judul), `@fontsource/ibm-plex-sans` (admin), atau `@fontsource-variable/newsreader` (editorial) yang ikut ter-bundle saat build.
- Hindari `<link>` Google Fonts CDN untuk aplikasi instansi/intranet atau CSP ketat.
- Khusus cetak resmi (seperti F4), gunakan font sistem aman (`Arial, Helvetica, sans-serif`, `9pt`).
- Aktifkan `font-variant-numeric: tabular-nums` secara global pada `body` atau minimal pada seluruh tabel, nominal, persentase, KPI, badge angka, kode bernomor (`01-12`), tanggal, dan paginasi.
- Beri warna pada kata kunci wordmark secara kontekstual (contoh: gelap di latar terang, emas terang di sidebar gelap) dan pastikan **shade warna brand pada wordmark identik** di halaman login, kepala sidebar, dan footer admin.
- Untuk aplikasi intranet/offline, verifikasi bahwa seluruh font, ikon, dan aset ekspor berasal dari **bundle lokal NPM/Vite**, bukan CDN eksternal.

## 2. Hirarki Radius, Border, & Elevasi

| Elemen | Radius | Elevasi / Border |
|---|---|---|
| Modal / Dialog | `16px` (`rounded-2xl`) | `0 24px 60px -12px rgb(15 23 42 / 0.28)` |
| Dropdown / Popover | `12px` (`rounded-xl`) | `0 12px 32px -8px rgb(15 23 42 / 0.14)` |
| Kartu / Pita / Alert | `12px` (`rounded-xl`) | `border 1px` hairline + `0 1px 3px rgb(15 23 42 / 0.04)` |
| Tombol / Select / Navlink | `8px` (`rounded-lg`) | Solid atau border `1px` |
| Input teks / Tombol kecil | `6px` (`rounded-md`) | Border kontras cukup (`#CBD5E1` light) |
| Checkbox / Kode `.navno` | `5px` | Border jelas / latar tetap |
| Badge / Sakelar / Radio / Ikon bulat | `9999px` (`rounded-full`) | Ring `1px` inset bila lembut |

Untuk dashboard publik berkonsep kartu besar terpisah (bila diminta eksplisit), skala boleh naik ke `30px` (kartu luar) dan `22px` (kanvas grafik dalam), tetapi **tetap** bedakan skala antar elemen.

## 3. Scrollbar Ramping (Chromium & Firefox Aman)
- Halaman utama/sidebar boleh menyembunyikan scrollbar (`scrollbar-width: none`) jika tidak membingungkan pengguna.
- Wadah data (`.tabel-wrap`, `.pilih-daftar`, `.dropdown-cari`, `.lini-gulir`) memakai bilah tipis `5px` tanpa tombol panah OS (`::-webkit-scrollbar-button { display: none }`).
- **Wajib** bungkus `scrollbar-width: thin` dalam `@supports not selector(::-webkit-scrollbar)` agar Chromium 121+ tetap menampilkan thumb `5px` custom.

## 4. Micro-Polish CSS
- **Autofill browser:** `box-shadow: 0 0 0 1000px var(--bg-input) inset; transition: background-color 9999s;` agar input autofill tidak kuning/biru di light maupun dark mode.
- **Selection & `caret-color`:** ikat warna `::selection` dan `caret-color` ke token primer/aksen.
- **Cursor eksplisit:** `cursor: pointer` untuk button, `[role='button']`, `summary`, `select`, checkbox, radio, range non-disabled.
- **`prefers-reduced-motion: reduce`:** matikan keyframe, shimmer, transisi padding, smooth scroll, dan transform `:active`/hover lift.
- **Animasi ringan (anti-lag):** gunakan properti GPU-only (`transform`, `opacity`) dengan durasi singkat (`120-220ms`) pada modal, toast, alert, dan lipat sidebar; hindari animasi blur/shadow berat yang membuat interaksi terasa lambat.
- **WCAG otomatis pada aksen dinamis:** jika user bisa mengganti warna aksen/tone, hitung relative luminance untuk memilih teks putih vs `#111113`, dan geser hue seri pembanding grafik minimal `40deg` (`ensureDistinctHue`) agar dua seri tidak bertabrakan.

## 5. Enam Bug Mode Gelap Nyata yang Wajib Dicegah

1. **Halaman login tertinggal terang:** pastikan seluruh permukaan form, panel showcase, dan input login ikut token `.dark`.
2. **Tombol paginasi disabled terlihat aktif:** turunkan opacity (`opacity-45`), ubah warna teks ke muted, dan beri `cursor-not-allowed`.
3. **Chart/peta tidak reaktif saat toggle tema:** gunakan `MutationObserver` pada `.dark` (atau reactive theme hook) untuk membaca ulang token warna ke canvas ECharts dan **watch** perubahan tema di widget peta Choropleth (jangan baca hanya sekali saat `onReady`!).
4. **Popup peta meng-hardcode teks gelap:** ganti `color:#171717` inline dengan variabel CSS agar selaras dengan background popup mode gelap.
5. **Tombol aksi & modal pencarian menghilang/menyatu:** periksa kontras tombol `+ Tambah`, `Linimasa`, tautan aksi, dan modal global search (`Ctrl+K`) di mode gelap.
6. **Dropdown berwarna mencolok di dark mode:** jangan memakai latar hijau/primer terang menyala pada panel dropdown mode gelap; gunakan permukaan gelap tenang + teks terang berkontras tinggi.

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

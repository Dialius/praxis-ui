# Shell, Sidebar, Topbar, Breadcrumb, Menu Search, & Login

## 1. Adaptive Shell by Role
- **Internal / Operator (many routes):** Persistent left sidebar (`256px` / `w-64`, collapsible to `64px` icon rail with flyout panel) + topbar + footer.
- **External / Public (few routes, `<= 5` items):** Lightweight horizontal topbar (plus identity/status sub-bar if needed). Separate public bundle from admin routes via lazy-loading.
- **Skip-link wajib:** `"Lewati ke konten utama"` (`sr-only focus:not-sr-only`) sebelum navigasi menuju `<main id="isi-utama" tabindex="-1">`.

## 2. Sidebar Ergonomis
- **Zero-FOUC collapse state:** Baca `localStorage` (`sidebar_state` / `menuRingkas`) dengan script inline kecil di `<head>` sebelum render pertama.
- **Shortcut toggle:** Dukung `Ctrl+\` (atau `Ctrl+B`) + tombol ikon tunggal ber-`aria-label` di kiri topbar.
- **Persistensi grup & scroll:** Simpan state grup collapsible di `localStorage` (`sidebar-group:<key>`), **kunci grup tetap terbuka** bila memiliki item aktif (`hasActiveItem`), simpan posisi scroll di `sessionStorage`, dan gulir ke item aktif **setelah `document.fonts.ready`**.
- **Animasi lipat grup:** CSS Grid `grid-template-rows: 1fr -> 0fr` + `opacity` (`220ms`), bukan `display: none` mendadak. Beri indentasi submenu ke kanan dengan garis vertikal tipis di kiri (`ml-3.5 border-l border-white/15 pl-2.5`) agar hierarki grup dan anak langsung terbaca.
- **Hover tanpa geser teks:** Padukan bar aksen kiri (`scaleY(0->1)`) dengan kompensasi padding kiri-kanan seimbang (`pl:14px pr:6px`).
- **Audit sidebar terbuka & terlipat:** Pastikan tidak ada item terpotong, scrollbar rapi/tersembunyi, dan ikon informatif (mis. inbox, notifikasi, aksi) tetap dipertahankan. Anti-slop bukan berarti menghapus semua ikon hingga steril.
- **Alignment nomor & ikon:** Gunakan lebar tetap (`.navno` untuk kode `01-12` dan `.navno-kosong` berikon `size-3.5` agar seluruh teks segaris).
- **Antrean badge nyata:** Tampilkan pil angka hanya pada menu dengan antrean tindakan aktif (berubah jadi titik kecil saat collapsed).
- **Mobile drawer (`< 1024px`):** Overlay drawer `w-64`/`w-[17rem] max-w-[85vw]` dengan backdrop blur tipis, **wajib auto-close** saat pindah halaman **dan** saat viewport di-resize kembali ke desktop (`>= 1024px`).

## 3. Topbar, Context Rail, & Duplikasi
- **Segmented Context Rail** (bila ada konteks global seperti Tahun/Versi): satukan selector dalam satu rel rapi berbatas vertikal halus dengan badge status statis (tanpa pulse/glow).
- **Anti-duplikasi status:** Tampilkan nama versi/status aktif **1 kali** di atas lipatan dengan kapitalisasi seragam (bukan `draf` lalu `DRAF` 3x berturut-turut).
- **Header publik transparan:** Pastikan teks tetap kontras >= `4.5:1` di atas hero maupun saat mulai scroll ke area konten terang.
- **Loading progress bar:** Bilah tipis `h-0.5` di bawah topbar untuk feedback transisi antar halaman (`router.on('start'/'finish')` / navigasi).

## 4. Breadcrumb Wajib (Level 2+)
- Tampilkan pada seluruh sub-halaman admin/publik (level 2 ke bawah).
- Resolver rute otomatis + dukungan **dynamic context override** (judul versi/proyek/indikator) yang otomatis di-reset saat pindah halaman.
- Beri `max-w` bertahap + `truncate` + atribut `title` tooltip untuk segmen panjang.
- Tandai segmen terakhir dengan `aria-current="page"` (teks non-link).

## 5. Auto-Search Menu Wajib (`>= 10` Menu / `>= 2` Grup)
- Letakkan di topbar (`"Cari menu..."`, optional shortcut `Ctrl+K`) atau di atas daftar menu sidebar.
- Filter live berdasarkan **judul menu + nama grup parent + kata kunci** (tampilkan jalur grup di hasil).
- Dukung navigasi keyboard `ArrowDown`/`ArrowUp`/`Enter`/`Escape`.
- Pada mobile (`390px`), bila input lebar disembunyikan di topbar, sediakan kotak cari di atas mobile drawer atau tombol ikon kaca pembesar `44x44px`.

## 6. Halaman Login Bersih
- **Layout:** Split-screen `~46%/54%` (desktop) yang tumpuk rapi di mobile tanpa scrollbar ekstra. Sisi kiri showcase warna brand dengan ornamen lokal **statis atau GPU-only sangat halus** yang menyesuaikan di tablet/mobile; sisi kanan form bersih langsung di atas kanvas.
- **Yang dibuang:** Bola 3D glossy, kubah berlebihan, grid kotak dekoratif, halo berkedip di belakang logo, dan animasi Lottie loop.
- **Form standar:** `min-h-11` input, `autocomplete="username"` / `"current-password"`, tombol lihat/sembunyi password wajib memakai **ikon mata** (bukan teks `"LIHAT"`, `tabindex="-1"` atau restore focus), opsi `"Ingat saya"` bila didukung backend, link kembali ke web publik, dan **wajib ikut mode gelap** bila app menyediakan dark mode.

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

# Mobile Layout, Kebersihan Komentar, & `stop-slop`

## 1. Mobile & Responsif (`antislop-layoutmobile`)

- **Reflow multi-state, bukan 2 state:** Definisikan minimal 3 keadaan (single column -> 2 kolom / 6 kolom tablet -> grid penuh desktop) berdasarkan titik konten mulai sempit, bukan sekadar daftar perangkat.
- **Skala mobile terpisah:** Turunkan padding seksi, ukuran heading (`clamp()`), dan gap di layar sempit. Hindari `100vh` (gunakan `auto` atau `dvh`).
- **Anti horizontal overflow & clipping:** Tidak boleh ada scrollbar horizontal di `body`. Bungkus tabel lebar dengan `overflow-x-auto overscroll-x-contain`, beri `min-w-0` pada anak flex/grid, dan jangan sembunyikan masalah dengan `overflow: hidden`.
- **Tap target & jarak:** Minimal `44x44px` (`min-h-11` / `size-11`) pada perangkat sentuh (`@media (pointer: coarse)`), dengan jarak aman antar tombol.
- **Pengganti hover-only:** Semua menu, tooltip, atau aksi yang muncul saat hover wajib punya ekuivalen ketuk dan feedback `:active`.
- **Navigasi mobile nyaman:** Hamburger berlabel/`aria-label`, auto-close drawer saat pindah halaman **dan** saat viewport melebar ke desktop, serta ruang bawah aman bila memakai bottom nav.

## 2. Kebersihan Komentar Kode (`antislop-code`)

**Batas scope:** Jika tugas hanya merapikan komentar, jangan menyentuh kode eksekusi, identifier, import, atau logika.

### Hapus Komentar Slop
- Separator dekoratif: `// ===== MAIN LOGIC =====`, `/* --- ROUTES --- */`.
- Mengulang baris jelas: `// Initialize count` di atas `let count = 0`, `// User class` di atas `class User`.
- Narasi langkah: `// Step 1: Validate`, `// Step 2: Process`, `// Step 3: Return`.
- Label kosong & TODO samar: `// Helper function`, `// Note: important`, `// TODO: improve this`.
- Echo JSDoc (`@param price The price`) & end markers (`} // end if`).
- Emoji komentar (`// OK`, roket, api) & komentar bertele-tele 4 baris untuk fakta 1 baris.

### Pertahankan Komentar Bernilai (1 sampai 2 baris)
- Aturan bisnis & alasan non-obvious (contoh: `// Disable on next tick so button name/value still submits`).
- Pertimbangan keamanan, konkurensi, protokol, workaround browser, dan lisensi.

## 3. Lima Penjaga Kejujuran (`stop-slop`)

1. **Placeholder & dummy:** Tidak ada `// TODO` kosong, stub return default, atau data dummy di jalur produksi. Bila belum bisa selesai penuh, nyatakan eksplisit.
2. **Error handling:** Tidak ada `try/catch` kosong atau fallback mock diam-diam saat API gagal (`401`/`500`). Laporkan error dengan pesan jelas dan aksi muat ulang.
3. **Kompleksitas:** Jangan tambah layer/abstraksi yang belum dipakai berulang. Solusi ringkas & benar > solusi "enterprise" rumit.
4. **Penamaan domain:** Pakai nama jelas sesuai istilah proyek (hindari `data`, `temp`, `item2`, `handleClick2`).
5. **Ambiguitas:** Tulis asumsi secara eksplisit sebelum mengode bila spesifikasi kurang jelas.

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

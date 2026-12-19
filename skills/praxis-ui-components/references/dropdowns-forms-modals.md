# Dropdown Buka Ke Bawah, Form, Modal, Konfirmasi, & Micro-Details

## 1. Dropdown Wajib Buka Ke Bawah + Auto-Search (`>= 6` Opsi)
- **Threshold auto-search:** `options.length >= 6` (atau override `data-cari` / `searchable`).
- **Arah wajib ke bawah:** Selalu `bottom: auto; top: rect.bottom + 6;`. **Jangan** pernah membalik ke atas (`bukaAtas`).
- **Anti-clipping:** Render panel via `position: fixed` (`z-index: 90`+) atau `createPortal(document.body)` agar tidak terpotong `overflow-hidden` di dalam kartu/modal.
- **Auto-nudge di luar modal:** Bila ruang bawah `< 210px` dan masih ada sisa gulir halaman, panggil `window.scrollBy({ top: Math.min(sisaGulir, 220 - ruangAwal), behavior: 'instant' })`. Tunda listener penutup scroll selama 1 tick (`setTimeout(..., 0)` + `rAF`) agar auto-nudge tidak langsung menutup panel.
- **Ukuran adaptif:** Lebar minimal `240px` (searchable) / `200px` (tanpa cari), dijepit ke `window.innerWidth - 16`. `maxHeight` menyesuaikan sisa ruang bawah.
- **Pencarian multi-kata:** Split spasi, cocokkan ke `${group} ${label} ${description} ${keywords}`, tombol `×` hapus query, pesan kosong `"Tidak ditemukan."`.
- **Auto-focus kondisional:** Fokus kotak cari **hanya** bila `window.matchMedia('(pointer: fine)').matches` agar keyboard virtual HP tidak meloncat terbuka menutupi opsi.
- **Keyboard penuh:** `ArrowDown`/`ArrowUp` (wrap + `scrollIntoView({ block: 'nearest' })`), `Home`/`End`, `Enter` (cegah submit form jika kosong), `Escape` (kosongkan cari dulu bila terisi, baru tutup & restore fokus), `Tab` (tutup tanpa mencuri fokus).
- **Alpine / dinamis (`x-if`, `x-for`):** Pantau perubahan DOM via `MutationObserver` dan bersihkan wrapper yatim otomatis.

## 2. Tombol & Kontrol Form Kustom
- **6 Semantik tombol:** Netral (`.btn`), Utama primer (`.btn-utama`), Sekunder tint brand (`.btn-sekunder`), Sunting amber lembut (`.btn-sunting`), Unduh biru lembut (`.btn-unduh`), Tegas solid amber tua khusus kunci final (`.btn-tegas`), Bahaya merah (`.btn-bahaya`). Beri jarak pemisah untuk aksi destruktif dari aksi utama/kunci.
- **File input Bahasa Indonesia:** Upgrade `input[type="file"]` menjadi `"Pilih berkas"` + `"Belum ada berkas dipilih"` / nama file / `"N berkas dipilih"`.
- **Checkbox, radio, range, date, switch:** `appearance: none` beraksen primer, range thumb `16px` berborder putih, date `tabular-nums`, toggle `.sakelar` di atas checkbox `sr-only`.
- **Custom `<details>/<summary>`:** Ganti segitiga native dengan chevron CSS berputar `-45deg -> 45deg`.
- **`RupiahInput` / `data-angka`:** Jangan pakai `<input type="number">` mentah. Gunakan `type="text"` + `inputMode="decimal"`/`"numeric"`, format ribuan live dengan **preservasi posisi kursor (`requestAnimationFrame`)**, dukung paste `"Rp 1.250.000"` atau `"1250000.00"`, dan bersihkan koma menggantung saat `onBlur`.
- **Guard klik ganda POST:** Set flag `dataset.sedangKirim`, disable tombol submit di `setTimeout(..., 0)` (agar `name`/`value` tombol tetap ikut terkirim!), dan reset pada `pageshow` (BFCache).
- **Footer form `.simpan-kaki`:** Taruh tombol simpan di footer kartu form, bukan `fixed bottom-0` atau `sticky bottom-0` viewport.

## 3. Modal, Notifikasi, & Pengganti `window.confirm()`
- **Backdrop blur penuh & kunci latar:** Gunakan `fixed inset-0 h-dvh` (bukan `h-screen` yang menyisakan strip tak ter-blur di bawah) dengan `bg-slate-900/45 backdrop-blur-sm`. Kunci scroll halaman latar (`overflow: hidden`) saat modal maupun modal pencarian global terbuka, dan pastikan dialog tetap terpusat meski halaman di-scroll mentok bawah.
- **Maksimal 1 scroll di dalam 1 modal:** Hindari double/nested scroll (hanya satu wadah isi modal yang bergulir, header & footer tetap `shrink-0`).
- **Bug CSS modal wajib dicegah:** Keyframe animasi modal **harus berakhir di `transform: none` tanpa `forwards`**, agar dropdown `position: fixed` di dalamnya tidak rusak *containing block*-nya.
- **Warning / alert / toast kustom:** Seluruh notifikasi harus mengikuti tema light/dark, memakai animasi ringan/cepat (hindari animasi berat/laggy), dan bebas teks dev bocor seperti `"akun demo"`.
- **Aksesibilitas modal:** `Escape` wajib menutup **semua** modal (tanpa kecuali!), focus trap `Tab`/`Shift+Tab`, kembalikan fokus ke pemicu asal, dan tanyakan `"Buang perubahan?"` bila form sudah kotor.
- **Reset form modal React:** Gunakan mount-guard `if (!open) return null` + prop `key` (hindari `useEffect` reset yang rawan flicker).
- **Konfirmasi destruktif:** Ganti 100% `window.confirm()` dengan dialog konfirmasi kustom (`role="alertdialog"`) yang memuat konteks aksi/nama item.

## 4. Micro-Details Interaksi Wajib
- `pointer: coarse`: naikkan tombol, input, select, tab, aksi bulat ke `min-h-11` / `size-11` (`44px`).
- Tactile `:active`: tombol `scale(0.98)` (90ms), pill `0.97`, ikon bulat `0.94`, checkbox/radio `0.92`.
- `overscroll-contain` pada modal/dropdown/sidebar/flyout; `overscroll-x-contain` pada tabel horizontal & strip tab.
- `scroll-margin-top` (`3rem-6rem`) pada target anchor agar tidak tertutup sticky header.
- Widget floating di sudut layar (mis. chat/aksesibilitas) dilarang menutupi teks atau kontrol pada mobile `390px`.
- Sanitasi HTML: selalu `escapeHtml()` sebelum menyuntikkan teks ke tooltip ECharts atau popup Leaflet/MapLibre.

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

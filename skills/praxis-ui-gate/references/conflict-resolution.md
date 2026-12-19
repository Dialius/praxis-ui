# Resolusi Konflik Antar Aturan Anti-Slop & Desain Referensi

Gunakan tabel ini agar penerapan `antislop` tetap tegas namun tidak kaku saat bertemu kebutuhan proyek nyata.

## 1. Pustaka Ikon (`R-04` vs `lucide-react` / SVG inline)
- **Aturan inti:** `antislop` tidak mengharamkan `lucide-react` atau icon pack rapi. Yang dilarang adalah ikon klise AI (`sparkle`, `robot`, `magic`, `orb`) dan pemakaian acak tanpa alasan.
- **Keputusan:** Pertahankan **satu** set ikon konsisten per proyek (mis. SVG inline `<x-ikon>` bergaris tegas untuk Blade atau `lucide-react` seragam untuk React/Vue), dan tulis alasan 1 baris di `DESIGN.md` (R-31). Jangan menghapus seluruh set ikon yang sudah terpakai seragam hanya karena stigma library.

## 2. Arah Desain (`R-37` vs DNA `praxis-ui`)
- **Aturan inti:** `praxis-ui` memberi disiplin struktur, aksesibilitas, dan komponen, **bukan** izin memaksa satu warna brand (mis. hijau daerah) ke semua proyek baru.
- **Keputusan:** Jika `DESIGN.md` atau arahan warna belum ada, tanyakan 1 pertanyaan singkat tentang identitas brand/warna. Jika user tidak bisa ditanya, beri label eksplisit **`"draft without direction"`** dan kunci dial **`ENERGY 1 / RHYTHM 1 / MOTION 1`**.

## 3. Scope Edit User vs Hard Gate (`R-33`, `R-03`, `R-25`)
- **Aturan inti:** Patuhi batas file yang boleh diubah user, namun **jangan** pernah mengubah status `FAIL` menjadi `PASS` demi menyenangkan user.
- **Keputusan:** Bila user melarang menyentuh `patch_dark.py` atau tap target `28x28px`, biarkan file/elemen itu tidak diubah, **tetap catat `R-33 FAIL` / `R-03 FAIL` (HIGH)** di laporan Delivery Gate, dan tawarkan perbaikan terpisah.

## 4. Mode Gelap (`R-21` & `R-34`)
- **Keputusan:** Light-only terkalibrasi sah bila produk/instansi memang tidak membutuhkan dark mode (misalnya aplikasi perencanaan atau anggaran internal). Namun bila toggle tema dipasang, **seluruh layar** (termasuk halaman login, disabled pagination, chart ECharts, dan popup/layer peta) wajib lulus uji kedua mode.

## 5. Glassmorphism (`R-10`)
- **Keputusan:** Kedua preset resmi `praxis-ui-visual` **LULUS `R-10`** selama alasan 1 baris ditulis di `DESIGN.md` (`R-31`):
  1. **Solid Editorial** (default untuk form/tabel sangat padat): maks 1-2 elemen blur (modal backdrop / sticky header).
  2. **Frosted Glossy Glass** (untuk dashboard modern/eksekutif atau permintaan user): opasitas tinggi `0.76-0.90`, `backdrop-filter: blur(14px-18px) saturate(140%-150%)`, tepi spekular `inset 0 1px 0`, kanvas ambient lembut, border input jelas, dan kontras teks teruji `>= 4.5:1`.
- **Tetap `FAIL R-10`:** glassmorphism AI murahan/keruh (`alpha < 0.65`), glow neon/ungu-pelangi, orb 3D dekoratif, atau teks/input sulit dibaca.

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

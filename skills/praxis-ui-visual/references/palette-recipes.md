# Resep Palet Teruji WCAG AA & Jebakan Warna

Semua angka dihitung memakai `contrast-check.py`. **Jangan** memaksa warna brand tertentu ke proyek baru; tanyakan identitas brand user terlebih dahulu (R-37), lalu gunakan resep ini sebagai titik kalibrasi.

## 1. Resep Konteks Brand (Opt-In)

### Resep A: Hijau Instansi Editorial
Cocok untuk perencanaan, keuangan daerah, dan aplikasi kerja padat tabel bernuansa hijau.
- Primer solid (`btn-utama`): `#007A34` (`#FFFFFF` = **5.48:1 PASS**), hover `#00632A` (**7.45:1 PASS**)
- Aksen ikon/border/ring (bukan bg teks putih): `#00923F`
- Sidebar: `#0B3D24` (sub/header `#072A19`), teks `#E6F4EC`, aksen emas `#FBBF24` (**7.37:1 PASS** di `#0B3D24`)
- Kanvas: `#F4F7F5` | Kartu: `#FFFFFF` | Batas: `#E2E8E4` | Sorot baris/aktif: `#ECFDF5` (teks `#064E3B` **9.23:1 PASS**)
- Teks utama: `#0F172A` | Teks sekunder: `#475569` (**7.03:1 PASS** di `#F4F7F5`)

### Resep B: Biru Eksekutif + Emas
Cocok untuk dashboard eksekutif, analitik multi-unit, dan portal data publik.
- Primer solid: `#185EA5` (`#FFFFFF` = **6.60:1 PASS**)
- Sidebar: `#0B3E74` (teks `#E5F0FA` = **9.29:1 PASS**)
- Aksen emas: `#EFA02A` (teks gelap `#442404` = **6.49:1 PASS**)
- Kanvas publik: `#EEF2F7` (muted `#5B6472` = **5.32:1 PASS**) | Admin muted: `#616161` di `#F5F5F5` (**5.68:1 PASS**)
- 6 Warna Chart Terkalibrasi (light): `#1A66B3`, `#EE9A1B`, `#18916C`, `#DA5A2F`, `#6659C0`, `#CE3B71`
- 6 Warna Chart (dark): `#4D96E6`, `#F0A638`, `#2EB88E`, `#E6734D`, `#9185E0`, `#E06C96`

### Resep C: Royal Blue Pelayanan Publik
Cocok untuk layanan perizinan, pengajuan, dan verifikasi lintas instansi.
- Sidebar: `#0B4F9C` (aktif `#FFFFFF` **8.04:1**, non-aktif `#C7DEFA` **5.84:1**)
- Primer solid: `#2563EB` (**5.17:1 PASS**) atau `#1D4ED8` (**6.70:1 PASS**; footer/header kuat)
- CTA kontras tinggi: `#EAB308` dengan teks `#0F172A` (**9.31:1 PASS**)
- Kanvas: `#F8FAFC` | Kartu: `#FFFFFF` | Batas: `#E2E8F0`
- Catatan penting: hindari mencampur `primary-500` (`#3B82F6`) dengan `indigo-600` (`#4F46E5`) dalam satu dashboard.

### Resep D: Charcoal Dimmed (Dark Mode Nyaman Mata)
Alternatif gelap yang tidak menyilaukan (bukan hitam pekat `#000000`).
- Kanvas: `#14171A` | Kartu: `#1B1F24` | Header/Filter: `#22272E` | Total beku: `#252C34` | Input: `#15191E` | Batas: `#2D333B`
- Teks judul: `#E6EDF3` (**14.02:1 PASS** di `#1B1F24`) | Sekunder: `#A5AFBC` (**7.46:1 PASS**)
- Aksen hijau: `#4EC483` (**7.53:1 PASS**), tombol hijau `#0E8541` (`#FFFFFF` = **4.72:1 PASS**)
- Primer biru gelap: `#559CE7` dengan teks gelap `#061D37` (**5.89:1 PASS**)
- Status terang: amber `#F0C451`, biru `#7CC4FA`, merah `#F48B8B`

## 2. Pasangan Badge Status Lulus AA

| Semantik | Teks | Latar | Rasio |
|---|---|---|---:|
| Final / Selesai / Sudah Cair | `#047857` atau `#065F46` | `#ECFDF5` | `5.21:1` / `7.29:1` |
| Sementara / Menunggu | `#9A4708` atau `#B45309` | `#FFFBEB` | `6.18:1` / `4.84:1` |
| Draf / Kegiatan | `#09325D` atau `#1D4ED8` | `#F0F9FF` / `#EFF6FF` | `12.12:1` / `6.16:1` |
| Lewat / Defisit / Perlu Perbaikan | `#B91C1C` | `#FEF2F2` | `5.91:1` |
| Kosong / Belum Diverifikasi | `#475569` | `#F8FAFC` | `7.24:1` |

## 3. Jebakan Hex Gagal AA (Jangan Dipakai untuk Teks Normal)

- `#FFFFFF` di `#00923F`: **4.05:1 FAIL**
- `#FFFFFF` di `#219653`: **3.78:1 FAIL**
- `#94A3B8` di `#FFFFFF`: **2.56:1 FAIL** (gagal teks besar juga)
- `#737373` di `#F5F5F5`: **4.35:1 FAIL**
- `#FFFFFF` di `#3B82F6`: **3.68:1 FAIL**
- `#FFFFFF` di `#EF4444`: **3.76:1 FAIL** (gunakan `#B91C1C` = `6.47:1`)

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

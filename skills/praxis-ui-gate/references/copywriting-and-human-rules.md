# Copywriting Anti-Slop & Aksesibilitas Manusia

## 1. Aturan Copywriting (`antislop-copywriting`)

### Wajib Dihindari
- **Em dash (`U+2014`) (`R-02`):** Ganti dengan koma, titik, titik dua, atau tanda kurung. Periksa juga ` -- ` dan kutipan laporan audit sendiri.
- **Kosakata kosong AI (`R-16`):** `unlock`, `elevate`, `empower`, `delve`, `showcase`, `testament`, `robust`, `game-changer`, `next-level`, `seamless`, `cutting-edge`, `revolutionary`, `revolusioner`, `terdepan`, `tanpa hambatan`.
- **CTA generik (`R-15`):** Ganti `Get Started`, `Learn More`, `Explore`, `Mulai Sekarang` dengan aksi spesifik seperti `Simpan Rancangan`, `Ajukan Verifikasi`, `Unduh Lampiran PDF`, atau `Reset filter`.
- **Klaim kosong & sosial proof palsu (`R-17`, `R-18`, `R-36`):** Jangan menulis `Dipercaya ribuan instansi`, `99.9% uptime`, atau kutipan fiktif.
- **Basa-basi chatbot & signposting:** Hapus `I hope this helps!`, `Let's dive in`, `Here's the thing`, `At its core`, serta penutup optimis kosong (`Masa depan cerah menanti`).
- **Pola ritme AI:** Hindari aturan-tiga paksa (`inovasi, inspirasi, dan integrasi`), paralelisme negatif (`Bukan sekadar dashboard, tapi command center`), kalimat staccato dramatis berturut-turut, dan ALL CAPS di tengah paragraf.
- **Pasif tanpa aktor & subjek benda mati:** Tulis siapa bertindak (`Kami memperbarui tarif` bukan `Keputusan telah dibuat`).
- **Emoji dekoratif:** Hapus emoji di heading, bullet, tombol, dan badge UI.
- **Bold & kutip berlebihan:** Pakai tegas hanya pada titik kunci, jangan menebalkan semua istilah.

### Loop Audit Copy (Draft -> Audit -> Final)
1. Tulis copy spesifik yang menyebut aksi dan fakta sumber.
2. Tanya dua hal: *"Apa yang membuat ini terdengar buatan AI?"* dan *"Apakah ada fakta/angka yang tidak berasal dari sumber?"*
3. Revisi dan pindai ulang karakter em dash (`U+2014`) dan buzzword.

## 2. Aturan Manusia & Kontras (`antislop-human`)

### Contrast Checker Script
Jalankan selalu script di folder skill ini:
```powershell
# Sesuaikan path ke lokasi instalasi skill praxis-ui-gate
python <praxis-ui-gate-dir>/scripts/contrast-check.py "#FFFFFF" "#007A34"
# Contoh global: python ~/.agents/skills/praxis-ui-gate/scripts/contrast-check.py "#FFFFFF" "#007A34"
# Contoh proyek: python .agents/skills/praxis-ui-gate/scripts/contrast-check.py "#FFFFFF" "#007A34"
```

### Rumus WCAG 2.x (Cadangan Bila Python Tidak Tersedia)
1. `L = 0.2126*R + 0.7152*G + 0.0722*B` (linearisasi kanal `c/255`: jika `<= 0.03928` bagi `12.92`, selain itu `((c + 0.055) / 1.055)^2.4`).
2. `Rasio = (L1 + 0.05) / (L2 + 0.05)` (`L1` lebih terang).
3. Ambang: teks normal >= `4.5:1`, teks besar `18px+` & batas kontrol non-teks >= `3.0:1`.

### Jebakan Nyata yang Sering Gagal AA
| Pasangan | Rasio | Teks Normal | Catatan |
|---|---:|:---:|---|
| `#FFFFFF` di `#00923F` | `4.05:1` | FAIL | Gunakan `#007A34` (`5.48:1`) |
| `#FFFFFF` di `#219653` | `3.78:1` | FAIL | Hijau terlalu terang untuk teks putih |
| `#94A3B8` di `#FFFFFF` | `2.56:1` | FAIL | Gagal normal & besar |
| `#737373` di `#F5F5F5` | `4.35:1` | FAIL | Gunakan `#616161` (`5.68:1`) |
| `#FFFFFF` di `#3B82F6` | `3.68:1` | FAIL | Gunakan `#2563EB` (`5.17:1`) |
| `#FFFFFF` di `#EF4444` | `3.76:1` | FAIL | Gunakan `#B91C1C` (`6.47:1`) |

### Keyboard, Fokus, Status, & Zoom
- Dilarang `outline: none` tanpa pengganti `:focus-visible` kontras >= `3:1`.
- Semua menu/dropdown/aksi harus bisa dipakai lewat `Tab`, `Enter`/`Space`, panah, dan `Escape` (modal).
- Jangan komunikasikan status hanya lewat warna: sertakan label teks atau ikon.
- Teks harus tahan zoom `200%` tanpa terpotong `overflow: hidden`.
- Input dekat dasar layar mobile wajib `scrollIntoView` saat fokus agar tidak tertutup keyboard virtual.

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

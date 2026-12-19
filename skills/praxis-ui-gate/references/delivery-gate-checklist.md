# Delivery Gate Checklist (4 Blok Wajib)

Setiap laporan audit atau penyerahan akhir UI wajib menyertakan status `PASS` atau `FAIL` per aturan disertai bukti konkret (output `contrast-check.py`, hasil klik, atau jalur file). Satu `FAIL` berarti hasil **belum siap kirim**.

## Blok 1: Hard Gate (Absolut, Tanpa Pengecualian)

Semua item wajib `PASS` (jawaban "tidak ada pelanggaran"):

- **R-02 (Copywriting):** Tidak ada em dash (`U+2014`) di UI, copywriting, komentar, maupun laporan audit.
- **R-03 (Mobile Responsiveness):** Nol overflow horizontal, teks tidak keluar wadah, kartu tidak bertabrakan, tap target >= `44x44px`.
- **R-17 (Data & Numbers):** Tidak ada angka/statistik/delta tren tanpa sumber nyata.
- **R-18 (Testimonials):** Tidak ada avatar AI, nama fiktif, atau ulasan karangan.
- **R-23 (Assets):** Tidak membuat logo, foto profil, statistik, atau struktur nav tanpa konfirmasi atau placeholder jujur (`[LOGO]`, `[REAL DATA]`).
- **R-24 (Navigation):** Tidak ada link navbar/sidebar mati menuju halaman yang belum ada.
- **R-25 (Color Contrast):** Semua pasangan warna diverifikasi `scripts/contrast-check.py` (normal >= `4.5:1`, besar `18px+` & non-teks >= `3.0:1`).
- **R-26 (Interactive Elements):** Setiap tombol, dropdown, link, modal, dan form bekerja nyata (atau diberi label `"Coming soon"` + `// TODO` bila disetujui).
- **R-27 (UI States):** Setiap tampilan data punya Empty (sebab + aksi berikutnya), Loading (berkonteks), dan Error (apa gagal + cara ulang).
- **R-28 (FAQ):** Tidak ada FAQ template generik.
- **R-32 (Keyboard):** Tab/Shift+Tab logis, Enter/Space aktif, Escape tutup modal, fokus terlihat jelas (dilarang `outline: none` tanpa pengganti >= `3:1`).
- **R-33 (No Patch Scripts):** Tidak ada script eksternal (Python/JS) yang mengubah CSS/source dengan `str.replace`.
- **R-34 (All Themes Work):** Jika ada toggle Light/Dark, kedua mode teruji (login, paginasi disabled, chart, peta, tombol aksi `+ Tambah`/`Linimasa`/`Ctrl+K`, serta dropdown tanpa warna mencolok).
- **R-35 (Verify Before Deliver):** Build/run bersih tanpa error console, **nol mojibake encoding**, **nol teks dev bocor (`"akun demo"`)**, modal 1 scroll + blur `h-dvh` + kunci scroll latar, disertai catatan click-through per elemen & ringkasan review before/after untuk redesign banyak halaman.
- **R-36 (No Fabricated Claims):** Tidak ada klaim keamanan/performa/kepatuhan tanpa bukti.
- **R-37 (Design Direction Required):** Ada `DESIGN.md`/arahan user; jika tidak ada, wajib berlabel `"draft without direction"` dengan dial `ENERGY 1 / RHYTHM 1 / MOTION 1`.
- **R-38 (Real Content or Honest Placeholder):** Tidak ada konten fiktif yang disamarkan seolah data produksi.

## Blok 2: Purpose-Gate (Teknik Boleh, Alasan Tertulis Wajib)

`FAIL` jika dipakai sebagai default tanpa alasan satu baris:

- **R-01 (Color & Gradients):** Tidak ada gradien biru-ungu/neon/rainbow default.
- **R-04 (Icons):** Tidak ada ikon klise AI (sparkle, robot, orb, magic); satu set ikon konsisten dengan alasan tertulis.
- **R-06 (Typography):** Tidak ada monospace besar atau uppercase wide-tracking tanpa alasan brand.
- **R-07 (Background):** Tidak ada grid/blueprint/dot pattern dekoratif tanpa identitas.
- **R-08 (Button Arrows):** Panah (`->`) bukan hiasan default di setiap tombol.
- **R-09 (Badges):** Tidak ada pill `"AI Powered"`, `"Beta"`, `"New"` atau eyebrow badge di atas H1 yang mengulang judul.
- **R-10 (Glassmorphism):** Maksimal 1-2 elemen blur untuk mode Solid Editorial, atau preset Frosted Glossy Glass terkalibrasi (opasitas `0.76-0.90`, specular `inset 0 1px 0`, kontras `>= 4.5:1`) dengan alasan tertulis 1 baris. Tolak glass AI murahan (`alpha < 0.65`, neon glow, orb 3D).
- **R-12 (Shadow):** Shadow hanya penanda elevasi fungsional.
- **R-13 (Glow):** Glow maksimal 1 sampai 2 elemen fokus, tanpa pulse abadi.
- **R-14 (Feature Cards):** Hindari kartu seragam kembar bila hierarki konten berbeda.
- **R-19 (Animations):** Selaras dial `MOTION`, berhenti di `prefers-reduced-motion: reduce`.
- **R-22 (Illustrations):** Tidak ada Undraw/Storyset/3D blob generik tanpa kaitan produk.

## Blok 3: Liveliness (Wajib Hidup & Spesifik)

Semua item wajib `YES`:

- Dial `ENERGY` / `RHYTHM` / `MOTION` (skala 1-3) dideklarasikan eksplisit sebelum generasi.
- Output sesuai dial (klaim `RHYTHM 3` tapi semua seksi seragam = `FAIL`).
- Ada satu focal point jelas per layar.
- Whitespace struktural (memisahkan dan memberi ritme).
- Ada satu aksen sengaja (bukan nol, bukan di mana-mana).
- Ada identity motif konsisten (mis. lockup tipografi, motif lokal statis, atau garis aksen bermakna).
- Design Read 1 baris sudah dinyatakan sebelum membangun.

## Blok 4: Craftsmanship & Quality Locks

Semua bebas pelanggaran:

- **C-1 Intentionality:** Tidak ada keputusan karena "default AI".
- **C-2 Functional Completeness:** Tidak ada tombol/kontrol mati.
- **C-3 Content-Driven Composition:** Tidak ada seksi pengisi template.
- **C-4 Resilience:** Tahan semua state, tema, breakpoint, dan keyboard-only.
- **C-5 Evidence Over Claims:** Semua fakta bisa diverifikasi.
- **R-05 (Page Structure):** Hindari template monoton, bento default, terminal palsu, 3 kolom harga paksa, logo bar fiktif, footer 4 kolom generik.
- **R-11 (Border Radius):** Hierarki radius jelas, bukan semua pill.
- **R-15 (CTA):** Spesifik aksi nyata (bukan `Get Started`, `Learn More`, `Try Now`).
- **R-16 (Buzzwords):** Bebas `AI Powered`, `Seamless`, `Revolutionary`, `Next Generation`, `Cutting Edge`, `Unlock`, `Elevate`.
- **R-20 (Visual Identity):** Masih terasa unik meski logo diganti.
- **R-21 (Dark Mode):** Tema dipilih berdasar alasan produk; jika toggle dijanjikan, bangun sekarang.
- **R-29 (Palette Cap):** Maksimal 2-3 warna inti + 1 aksen (netral tidak dihitung).
- **R-30 (No Product Clones):** Tidak meniru Linear/Vercel/Stripe/Notion tanpa diminta.
- **R-31 (Write the Reason):** Alasan 1 baris tersedia untuk warna, layout, tipografi, spasi, kartu, dan ikon.

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

# Aturan Khusus User & Checklist Micro-Details

Aturan yang secara eksplisit dikunci user untuk selalu aktif pada paket `praxis-ui`:

1. **Auto-Search Menu, Filter, & Dropdown Banyak:** Menu (`>= 10` item atau `>= 2` grup collapsible) wajib punya kotak pencarian menu; filter/dropdown (`>= 6` opsi) wajib punya pencarian multi-kata (`pointer: fine` auto-focus).
2. **Breadcrumb Navigasi:** Wajib tampil di level 2+ dengan resolver dinamis, `truncate` + `title` tooltip, dan `aria-current="page"`.
3. **Fitur Sort Tabel/Daftar:** Wajib `aria-sort`, `<button>` dalam `<th>`, 3 state ikon (netral/asc/desc), nilai `null`/`NaN`/`'-'` selalu di akhir, `localeCompare('id', { numeric: true, sensitivity: 'base' })`, dan sinkron URL.
4. **Micro-Details yang Tidak Boleh Terlewat:**
   - Tap target `44px` pada `@media (pointer: coarse)`.
   - Tactile `:active` scale (`0.98..0.92`) + `prefers-reduced-motion: reduce`.
   - `autofill` override, `caret-color`/`::selection` selaras brand, `overscroll-contain`, `scroll-margin-top`.
   - `tr[data-href]` mengabaikan klik saat `getSelection()` aktif.
   - Modal animasi berakhir `transform: none` tanpa `forwards`.
   - POST double-submit guard `setTimeout(..., 0)` + reset di `pageshow`.
   - Tanggal `YYYY-MM-DD` ditambah `'T00:00:00'`; fallback kosong seragam `'-'`.
   - CSV ekspor memakai UTF-8 BOM `\uFEFF`, `;`, dan proteksi formula injection (`'`).
   - `escapeHtml()` pada tooltip grafik & popup peta.
   - Paritas dark mode penuh: login, disabled pagination, ECharts `MutationObserver`, popup/layer peta, tombol aksi (`+ Tambah`, `Linimasa`, `Ctrl+K` modal), dan dropdown tidak berwarna mencolok.
   - 1 area scroll per modal, backdrop blur penuh `fixed inset-0 h-dvh`, kunci scroll latar, tombol lihat password ikon mata, custom tooltip linimasa tanpa tanggal ganda, nol mojibake encoding, nol teks `"akun demo"`, serta verifikasi NPM bundle lokal vs CDN.
   - Ringkasan review before/after (dan saran versi pembanding/checkpoint) pada redesign banyak halaman tanpa menghilangkan fitur asli.
5. **Model Dual-Invocation:** Mention `praxis-ui` sekali agar otomatis menyesuaikan kebutuhan, atau mention sub-skill spesifik (`-visual`, `-components`, `-flow`, `-code`, `-gate`).
6. **Atribusi Penulis:** `VinTheGreat | Dialius` (`https://github.com/Dialius/`).

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

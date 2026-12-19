# KPI, Tabel Data Padat, Fitur Sort, Filter, & Pagination

## 1. Kartu KPI & Ringkasan Metrik
- **Default untuk app padat data (`.pita-metrik`):** Satu pita tunggal bersekat `divide-y lg:divide-x`, 3 sampai 5 kolom, tinggi label seragam sehingga angka `tabular-nums` sejajar horizontal. **Tanpa** kotak ikon pastel berulang dan **tanpa** progress bar mini dekoratif.
  - Maksimal 1 sel sorotan (`.pita-sorot`, garis atas `2.5px` primer).
  - Sel negatif/defisit memakai `.pita-waspada` (garis atas `2px` merah + teks `#B91C1C`).
- **Kartu eksekutif terpisah (dashboard publik):** Kunci tinggi header (`min-h-[38px]`) + footer `mt-auto` agar angka sejajar lintas baris. Delta hanya ditampilkan bila periode pembanding nyata dan dinamai. Tolak pola warna kartu selang-seling hijau/putih yang tidak semantik.
- **Teks terpotong:** Beri `title` tooltip bila label berpotensi ter-truncate.

## 2. Tabel Editorial Padat
- **Header:** `sticky top-0 z-10`, sentence case (bukan ALL CAPS wide-tracking), `whitespace-nowrap`, `scope="col"`, **tanpa border vertikal** antar kolom.
- **Anti double-border:** Reset `rounded-none border-0` pada `.tabel-wrap` di dalam `.kartu-tabel`.
- **Frozen total & matriks lebar:**
  - `.jumlah-beku`: `sticky bottom-0 z-10` dengan `shadow-[inset_0_1px_0_#cbd5e1]`.
  - `.tabel-beku-kiri`: kolom pertama `sticky left-0 z-10 border-r`, sudut (`th:first-child`, `.jumlah-beku td:first-child`) `z-20`.
- **Scroll terukur:** Pasangkan `max-h-[62vh]` (`.tabel-gulir`) **hanya** bila tabel memiliki `.jumlah-beku`. Untuk tabel panjang biasa, biarkan scroll utama halaman bekerja tanpa perangkap scroll ganda.
- **Indikator overflow horizontal:** Saat tabel melebihi lebar kartu, beri fade tepi atau kolom aksi sticky kanan agar kolom terpotong tidak terlihat "terputus".
- **Alignment baku:** Teks rata kiri, kode `font-mono text-xs`, nominal/angka/persen rata kanan `tabular-nums`, hitungan status pendek rata tengah (nilai `0` diredam `text-muted-foreground`).
- **Inline progress bar:** Track `h-2 rounded-full`, label persen kanan lebar tetap `w-12 text-right tabular-nums`, clamp `Math.min(100, val)`.
- **Baris klik (`tr[data-href]`):** Jadikan judul utama tetap `<a href="...">` untuk aksesibilitas. Handler klik baris mendukung Ctrl/Cmd+klik (tab baru), mengabaikan elemen interaktif (`a, button, input, select, textarea, label`), dan **mengabaikan jika user sedang menyeleksi teks** (`window.getSelection().toString().trim()`).
- **Sorot baris tersimpan:** Flash `#FEF3C7 -> transparent` (`2.5s`) pada baris yang baru diperbarui.
- **Kebersihan sel & tombol baris:** Hindari ikon centang dekoratif berulang di dalam sel tabel dan hindari tombol teks berulang (seperti `"Buka"`) pada setiap baris padat; gunakan tombol ikon aksi bulat ringkas dengan `aria-label` dan tooltip.
- **Audit kelurusan & tombol CRUD:** Periksa keselarasan ukuran, warna, dan ikon seluruh tombol CRUD lintas halaman serta kelurusan alignment antar kolom, label, dan input.

## 3. Linimasa / Gantt Polish
- Gunakan **custom themed hover tooltip** untuk menampilkan teks lengkap batang linimasa atau teks terpotong (hindari tooltip kuning bawaan OS).
- Tampilkan **inti tugas saja** di dalam batang linimasa (jangan mengulang rentang tanggal yang sudah tertera di sumbu waktu).

## 4. Spesifikasi Standar Fitur Sort
1. Markup: `<th scope="col" aria-sort="none|ascending|descending"><button type="button">Label <Icon/></button></th>`.
2. Tiga state ikon jelas: netral (redup, menguat saat hover), ascending (panah atas warna primer), descending (panah bawah warna primer).
3. **Aturan null-last:** Nilai `null`, `undefined`, `NaN`, atau `'-'` selalu diletakkan di **akhir** untuk arah `asc` maupun `desc`.
4. Komparasi teks Bahasa Indonesia: `a.localeCompare(b, 'id', { numeric: true, sensitivity: 'base' })`.
5. Sinkronkan `sort` dan `dir` ke query URL (`URLSearchParams`) bila memakai server-side pagination/filter.

## 4. Filter Bar & Pagination
- **Strip `.bar-filter`:** Samakan tinggi tombol & input (`min-h-[38px]` desktop, `44px` sentuh). Beri `min-w` aman pada select filter agar label tidak terpotong menjadi `"Semua T..."`.
- **Filter 2 tingkat:** Untuk `> 5` filter, tampilkan 3-5 filter utama lalu lipat sisanya ke tombol `Saringan lanjutan` berpenghitung aktif.
- **Sync URL:** Simpan filter aktif (`q`, kategori, tahun, status, `page`, `per_page`, `sort`, `dir`) di URL query agar tahan refresh dan bisa dibagikan.
- **Pagination:** Default `10 / hal` (`5, 10, 15, 20, 50, 100`), ringkasan `"Menampilkan 1-10 dari N data"`, window maks 7 token + ellipsis, sembunyikan first/last di mobile. **Wajib redam tombol disabled** (`opacity-45 cursor-not-allowed`) pada light **maupun dark mode**.

## 5. Ekspor CSV / Excel Aman
- Gunakan UTF-8 BOM (`\uFEFF`) dan pemisah `;` agar langsung rapi di Excel Indonesia.
- **Proteksi formula injection:** Tambah prefiks `'` pada nilai string berawalan `=`, `+`, `-`, `@`, `\t`, atau `\r`.

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

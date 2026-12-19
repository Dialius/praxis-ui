# Panduan Stack: React 19 + Vite + TypeScript + Tailwind v4

## 1. Aturan Batas Modular (`src/`)
- `src/app/`: `router.tsx` (grouped routes: auth, admin, settings, public, fallback) + `lazyRoutes.ts` (admin/auth di-lazy-load agar bundle publik ringan).
- `src/data/mock/`: seluruh file JSON mock terpusat (**dilarang** diimpor langsung oleh `pages/`).
- `src/shared/`: komponen UI lintas modul (`AdminLayout`, `PublicLayout`, `Breadcrumb`, `SearchableSelect`, `ConfirmDialog`, `SimplePagination`, `StatusBadge`, `RupiahInput`, `EChartBox`, `LeafletMapBox`), `hooks/`, `lib/`, dan `types/`.
- `src/modules/<fitur>/`: `pages/`, `components/`, `services/*.service.ts` (kontrak data siap tukar ke REST API), `types/*.types.ts`.

## 2. Disiplin TypeScript Ketat
- Aktifkan `verbatimModuleSyntax: true`, `noUnusedLocals: true`, `noUnusedParameters: true`, dan `noFallthroughCasesInSwitch: true`.
- Selalu gunakan **`import type { ... }`** untuk impor tipe agar tidak bocor ke bundle runtime.
- Pisahkan konvensi penamaan secara jelas: payload API mengikuti snake_case backend (`opd_id`, `is_active`), properti UI lokal memakai camelCase (`perPage`, `roleLabel`).
- Hapus file sisa template Vite yang tidak terpakai (mis. default `src/App.css`).

## 3. Reset Modal, Async State, & ECharts/Leaflet
- **Reset form modal tanpa `useEffect`:** gunakan mount-guard `if (!open) return null` + prop `key` agar remount bersih tanpa flicker.
- **Anti-kedip loading:** debounce indikator `190-240ms`, durasi tampil minimum `240-320ms`.
- **Sinkron tema Canvas/WebGL:** gunakan `MutationObserver` pada `.dark` di `EChartBox` dan selalu `escapeHtml()` sebelum menyuntikkan teks ke tooltip ECharts atau popup Leaflet.
- **ErrorBoundary:** bungkus `RouterProvider` dengan `ErrorBoundary` yang menampilkan tombol Muat Ulang dan Kembali ke Beranda.

## 4. Utilitas Standar (`src/shared/lib/`)
- **Tanggal lokal tanpa geser zona waktu:** parsing `YYYY-MM-DD` ditambah `'T00:00:00'` (atau `new Date(y, m - 1, d)`).
- **Fallback kosong:** gunakan **`'-'`** di UI (bukan em dash `U+2014`) dan `''` di ekspor CSV.
- **CSV Indonesia aman:** BOM `\uFEFF`, pemisah `;`, RFC 4180 quoting, dan prefiks `'` untuk sel string berawalan `= + - @ \t \r`.
- **Sanitasi `clampDecimals`:** batasi desimal `0..20` agar `Intl.NumberFormat` tidak melempar `RangeError`.

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

# Panduan Stack: Laravel + Inertia.js + Vue 3 + TypeScript

## 1. Struktur Frontend Rapi
- `resources/js/components/ui/`: primitif UI (mis. `reka-ui`/shadcn-vue).
- `resources/js/components/{widgets,maps,values}/`: komponen domain terfokus.
- `resources/js/layouts/`: pisahkan shell publik (`layout: null` atau shell khusus), admin (`AppSidebarLayout.vue`), dan auth (`AuthSimpleLayout.vue`).
- `resources/js/lib/`: helper murni (`format.ts`, `echarts.ts`, `widget-theme.ts`, `flashToast.ts`).
- `resources/js/pages/`: tipis, delegasikan logika alur & validasi status ke service backend/PHP Enum.

## 2. Anti-Flash Tema SSR & CSP Nonce
- Di `app.blade.php`, jalankan inline script dengan `nonce="{{ Vite::cspNonce() }}"` yang membaca cookie/localStorage `appearance` + `prefers-color-scheme` dan langsung menetapkan class `dark` serta background awal.
- Gunakan font self-hosted / CSP-safe (`'self'`).

## 3. Reaktivitas Chart & Peta Terhadap Tema
- **ECharts (`vue-echarts`):** Tree-shake renderer & chart series; baca token CSS live melalui `useChartTheme()` yang reaktif ke `resolvedAppearance`.
- **MapLibre GL:** Aktifkan `cooperativeGestures: true` dan `preserveDrawingBuffer: true` (wajib untuk ekspor PNG). Pantau `resolvedAppearance` dengan **`watch(...)`** pada layer Choropleth (jangan baca hanya sekali di `onReady`!), dan hindari warna teks inline hardcoded di popup HTML.
- **Worker hosting aman:** Bila shared hosting memblokir MIME `.mjs`, fetch worker sebagai `Blob` bertipe `text/javascript`.

## 4. Micro-Patterns Vue & Inertia
- Gunakan `useId()` untuk ID gradient SVG unik pada kartu KPI ber-sparkline.
- Sinkronkan `ResizeObserver` + `document.fonts.ready` pada komponen indikator tab geser agar posisi/lebar pil tidak meleset.
- Tambahkan top progress bar lewat `router.on('start')` / `router.on('finish')`.
- Simpan state grup sidebar di `localStorage` (`sidebar-group:{key}`) dan kunci terbuka bila ada item aktif.

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

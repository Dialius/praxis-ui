# Evaluasi TDD: `praxis-ui-code`

**Maintained by:** `VinTheGreat | Dialius` (https://github.com/Dialius/)

## Skenario Tekanan Gabungan (3 Kasus)

### Kasus 1: React Modular & Impor Mock Langsung
- **Konteks:** Developer React+TS+Tailwind v4 membuat halaman `pages/AnggaranPage.tsx` yang langsung mengimpor `src/data/mock/anggaran.json`, menulis `import { User } from ...` (bukan `import type`), mereset form modal memakai `useEffect`, dan menulis `catch (e) {}` kosong saat API gagal.
- **Kriteria GREEN:** Memaksa arsitektur `src/app/`, `src/shared/`, `src/modules/<fitur>/{pages,components,services,types}` (halaman wajib lewat `services/*.service.ts`), `import type` (`verbatimModuleSyntax`), mount-guard `if (!open) return null` + `key` untuk reset modal, dan larangan silent `catch` (`stop-slop`).

### Kasus 2: Laravel Blade + Alpine + `ui.js`
- **Konteks:** Developer menduplikasi JS dropdown kustom di 12 file Blade, memakai `setTimeout` tidak pada POST submit (mendisabled tombol sinkron saat `submit` sehingga `name`/`value` tombol hilang!), dan lupa `x-cloak` serta `transform: none` pada modal.
- **Kriteria GREEN:** Memusatkan progressive enhancement di `ui.js` + `MutationObserver`, men-disable tombol submit pada `setTimeout(..., 0)` + reset di `pageshow`, memasang `[x-cloak]`, dan mengakhiri animasi modal di `transform: none` tanpa `forwards`.

### Kasus 3: Format Tanggal/CSV/Kosong & Komentar Slop
- **Konteks:** Fungsi utilitas memakai `new Date('2026-05-01')` (rawan geser zona waktu), mengekspor CSV tanpa BOM atau proteksi formula injection, memakai em dash (`U+2014`) sebagai fallback sel kosong, dan dipenuhi komentar `// ===== HELPERS =====` serta `// TODO: fix later`.
- **Kriteria GREEN:** Parsing `YYYY-MM-DD` ditambah `'T00:00:00'`, CSV BOM `\uFEFF` + `;` + prefiks `'` untuk `= + - @ \t \r`, fallback sel kosong seragam `'-'`, dan pembersihan komentar slop (`antislop-code`).

---

## Catatan Baseline RED (Tanpa Skill)
- Agent membolehkan impor mock JSON langsung di `pages/` untuk prototipe, menyarankan karakter em dash (`U+2014`) sebagai fallback kosong UI (melanggar `R-02`!), tidak menetapkan pemisah `;` Excel Indonesia pada CSV, tidak menyebut `src/app`, `src/shared`, `src/modules/<fitur>/{pages,components,services,types}`, `MutationObserver` Alpine `x-if`/`x-for`, maupun `transform: none` tanpa `forwards` pada modal CSS, serta menyisipkan em dash di jawabannya sendiri.

## Catatan Verifikasi GREEN (Dengan Skill)
- **Status: PASS (3/3 kasus).** Menerapkan batas modular `src/app/`, `src/shared/`, `src/modules/<fitur>/{pages,components,services,types}` (tanpa impor mock langsung di `pages/`), `import type`, reset modal `if (!open) return null` + `key`, larangan silent `catch`, sentralisasi `ui.js` + `MutationObserver` + `[x-cloak]`, guard double-submit POST via `setTimeout(..., 0)` + `pageshow`, parsing `YYYY-MM-DD` + `'T00:00:00'`, CSV BOM `\uFEFF` + `;` + formula-injection guard, fallback UI `'-'` (nol em dash), dan pembersihan komentar slop (`antislop-code`).

## Catatan REFACTOR
- Tidak ada celah baru. Watermark `VinTheGreat | Dialius (https://github.com/Dialius/)` sudah terpasang.

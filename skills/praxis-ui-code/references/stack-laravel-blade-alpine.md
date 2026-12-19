# Panduan Stack: Laravel Blade + Alpine.js + `ui.js`

## 1. CSS & Token Layer (`resources/css/app.css`)
- Muat `@fontsource-variable/*` di atas stylesheet (offline-first).
- Petakan warna brand lewat `@theme` dan variabel semantik di `:root` (`--warna-kanvas`, `--warna-permukaan`, `--warna-batas`, `--warna-teks`, `--warna-teks-sekunder`).
- Sertakan `[x-cloak] { display: none !important; }` agar elemen Alpine tersembunyi tidak berkedip.
- Bungkus `scrollbar-width: thin` dalam `@supports not selector(::-webkit-scrollbar)` untuk menjaga scrollbar kustom `5px` di Chromium.
- Pastikan keyframe modal berakhir di **`transform: none` tanpa `forwards`**, agar dropdown `position: fixed` di dalam modal tidak rusak.

## 2. Progressive Enhancement Terpusat (`resources/js/ui.js`)
Jangan menduplikasi script di setiap Blade view. Kelola satu kali di `ui.js`:
- **Dropdown kustom (`AMBANG_CARI = 6`):** Upgrade `<select.input:not([multiple]):not([size])>`, selalu `bottom: auto`, fixed positioning, auto-nudge + 1-tick scroll delay, auto-focus hanya `(pointer: fine)`.
- **Sinkronisasi Alpine `x-if` / `x-for`:** Hook `HTMLOptionElement.prototype.selected` & properti `value`, lalu pantau penambahan/penghapusan DOM dengan `MutationObserver` untuk membersihkan wrapper yatim.
- **File input Bahasa Indonesia:** Upgrade `input[type="file"].input` menjadi `"Pilih berkas"` + `"Belum ada berkas dipilih"`.
- **Guard klik ganda POST:**
  ```js
  document.addEventListener('submit', (e) => {
    const form = e.target;
    if (!(form instanceof HTMLFormElement) || form.method.toLowerCase() !== 'post') return;
    if (form.dataset.sedangKirim === '1') {
      e.preventDefault();
      return;
    }
    form.dataset.sedangKirim = '1';
    const submitBtns = form.querySelectorAll('button[type="submit"], input[type="submit"]');
    // Defer disable to next tick so clicked button name/value still submits in POST payload.
    setTimeout(() => {
      submitBtns.forEach((btn) => {
        btn.disabled = true;
        btn.classList.add('btn-proses');
      });
    }, 0);
  });
  window.addEventListener('pageshow', () => {
    document.querySelectorAll('form[data-sedang-kirim="1"]').forEach((form) => {
      delete form.dataset.sedangKirim;
      form.querySelectorAll('.btn-proses').forEach((btn) => {
        btn.disabled = false;
        btn.classList.remove('btn-proses');
      });
    });
  });
  ```
- **Dialog konfirmasi kustom (`data-konfirmasi`):** Menggantikan 100% `window.confirm()`, lengkap dengan focus trap `Tab`/`Shift+Tab`, `Escape`, dan pemulihan fokus ke pemicu asal.
- **Row click (`tr[data-href]`):** Abaikan elemen interaktif & abaikan bila `String(window.getSelection()).trim()` tidak kosong; dukung Ctrl/Cmd+klik.

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

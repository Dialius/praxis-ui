# Utilitas Pendukung (`scripts/`)

## `contrast-check.py`

Script verifikasi matematis rasio kontras WCAG 2.x untuk memeriksa setiap pasangan warna teks dan latar tanpa menebak dengan mata. Salinan portabel juga dibundel di `skills/praxis-ui-gate/scripts/contrast-check.py`.

Contoh penggunaan:

```bash
python scripts/contrast-check.py "#FFFFFF" "#007A34"
```

Ambang batas standar WCAG AA (`R-25`):
- Teks normal: minimal `4.5:1`
- Teks besar (18px+): minimal `3.0:1`
- Batas komponen UI non-teks & indikator status: minimal `3.0:1`

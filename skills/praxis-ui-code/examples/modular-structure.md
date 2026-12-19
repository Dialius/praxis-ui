# Contoh Struktur Modular & Helper Aman

## 1. Pohon Folder React + Vite + TS

```text
src/
├── app/
│   ├── router.tsx
│   └── lazyRoutes.ts
├── data/
│   └── mock/
│       └── anggaran.json
├── shared/
│   ├── components/
│   │   ├── AdminLayout.tsx
│   │   ├── Breadcrumb.tsx
│   │   ├── ConfirmDialog.tsx
│   │   ├── RupiahInput.tsx
│   │   ├── SearchableSelect.tsx
│   │   └── SimplePagination.tsx
│   ├── hooks/
│   │   ├── useAdminBreadcrumbs.ts
│   │   ├── useLoading.ts
│   │   └── useTheme.ts
│   ├── lib/
│   │   ├── cn.ts
│   │   ├── csvExport.ts
│   │   └── format.ts
│   └── types/
│       └── common.ts
└── modules/
    └── anggaran/
        ├── components/
        │   └── AnggaranFormDialog.tsx
        ├── pages/
        │   └── AnggaranIndexPage.tsx
        ├── services/
        │   └── anggaran.service.ts
        └── types/
            └── anggaran.types.ts
```

## 2. Snippet Utilitas Tanggal, Fallback, & CSV Aman (`src/shared/lib/csvExport.ts` + `format.ts`)

```ts
export function formatDateId(isoDate: string | null | undefined): string {
  if (!isoDate) return '-';
  // Append local midnight so YYYY-MM-DD never shifts backward in negative UTC offsets.
  const normalized = /^\d{4}-\d{2}-\d{2}$/.test(isoDate) ? `${isoDate}T00:00:00` : isoDate;
  const date = new Date(normalized);
  if (Number.isNaN(date.getTime())) return '-';
  return new Intl.DateTimeFormat('id-ID', { day: '2-digit', month: 'short', year: 'numeric' }).format(date);
}

function escapeCsvCell(value: unknown): string {
  const raw = value === null || value === undefined ? '' : String(value);
  const safe = /^[=+\-@\t\r]/.test(raw) ? `'${raw}` : raw;
  return /[;"\n\r]/.test(safe) ? `"${safe.replace(/"/g, '""')}"` : safe;
}

export function buildIndonesianCsv(headers: string[], rows: unknown[][]): string {
  const lines = [headers.map(escapeCsvCell).join(';')];
  for (const row of rows) {
    lines.push(row.map(escapeCsvCell).join(';'));
  }
  return `\uFEFF${lines.join('\r\n')}`;
}
```

## 3. Reset Modal Bersih Tanpa `useEffect`

```tsx
export function AnggaranModal({ open, recordKey, initialName, onClose }: Props) {
  if (!open) return null;
  return <AnggaranFormBody key={recordKey} initialName={initialName} onClose={onClose} />;
}
```

*Maintained by VinTheGreat | Dialius (https://github.com/Dialius/)*

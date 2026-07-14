# configts

Contoh project TypeScript sederhana.

## Requirements

- Node.js
- TypeScript (`npx tsc` akan otomatis download jika belum terinstall)

## Build

Compile file `.ts` ke folder `dist/`:

```bash
npx tsc
```

## Run

Jalankan hasil build dengan Node:

```bash
node dist/index.js
```

## Struktur

- `index.ts` — source code TypeScript
- `tsconfig.json` — konfigurasi compiler TypeScript
- `dist/` — hasil compile (JS, source map, declaration files)

# Arsitektur IkiApi

```
scrape  →  build  →  validate  →  deploy
(adapter   (shard per   (quality   (Pages +
 upstream +  kode, tanpa  gate 100%)  Releases)
 checkpoint) OOM)
```

## Konvensi shard (pola akses)

| Data | Pola |
|---|---|
| Sekolah per NPSN | `/v1/schools/npsn/{2huruf}/{5huruf}.json` |
| Sekolah per kecamatan | `/v1/schools/district/{prov}/{kec}.json` |
| Cari per kab/kota | `/v1/search/regency/{kode}.json` |
| Tokenizer | `/v1/search/tokens/{2huruf}.json` |
| GPS tile | `/v1/geo-index/tiles/{lat}_{lng}.json` (grid 0,5°) |
| Kode pos | `/v1/postal/{3digit}.json` |
| Desa per kab | `/v1/wilayah/villages/regency/{kode4}.json` |
| Kampus per provinsi | `/v1/universities/by-province/{slug}.json` |
| GeoJSON | `/v1/geojson/{provinces|regencies-{2digit}}.geojson` |

Prinsip: **tanpa query server** — semua filter terjadi di klien/SDK dari shard kecil.

## Direktori sumber

- `src/scrapers/` — adapter upstream (Kemendikdasmen, PDDikti, desa) + checkpoint resume.
- `src/builders/` — sharder, search, geo, postal, analitik, kualitas, diff, PT, desa, docs/situs.
- `src/sdk/` — JS/TS + `.d.ts`, Python, PHP (masing-masing 1 file).
- `src/widgets/` — Web Components `<iki-api-*>`.
- `workers/` — Cloudflare Workers edge (opsional).
- `scripts/` — util one-shot (`overlay-enriched.mjs`).
- `data/seed/` — seed tracked (kampus CSV); `data/raw/` gitignored.

## Quality gate

`npm run validate` (lunak) / `validate:strict` (keras): validitas baris,
kelengkapan field, checksum rilis, diff vs baseline. Status di
`/v1/quality-report.json` + badge `/v1/badges/*.json`.

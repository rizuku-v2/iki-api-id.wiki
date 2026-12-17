# Roadmap IkiApi

Status hidup: [project IkiApi](https://github.com/rizuku-v2/iki-api-id/projects) + milestone `v1.3`.

## Sekarang (v1.3)

| # | Item | Status |
|---|---|---|
| 1 | Pantau DOB pasca-moratorium 2027 | Siaga (regulasi ditarget rampung akhir 2026) |
| 2 | Sisa ±84 kecamatan tak-terpetakan desa | Analisis siap, butuh crosswalk manual |
| 3 | Akreditasi kampus | Terblokir upstream (PDDikti tanpa API publik) |
| 4 | Refresh Kepmendagri tahunan | Rutin tiap semester II |
| 5 | Showcase widget + contoh integrasi | Docs |
| 6 | SDK parity test lintas bahasa | DX |

## Berikutnya (v1.4+, tentative)

- Peta choropleth per-kabupaten di halaman Analitik.
- Endpoint ringkas `v1/rankings.json` → tabel di situs.
- Data pulau (Kepmendagri) sebagai modul opsional.
- Mirror dataset ke Zenodo/DOI bila traffic naik.

## Prinsip

1. **Statis dulu** — fitur baru wajib bisa disajikan sebagai file.
2. **Nol dependensi runtime** — build + SDK tetap zero-dep.
3. **Jujur soal gap** — empty-state > data palsu.

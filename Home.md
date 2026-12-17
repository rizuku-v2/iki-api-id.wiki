# ꦲꦶꦏꦶ IkiApi Wiki

**Pangkalan Data Terbuka Indonesia** — 561rb sekolah, 83rb desa, 4.303 kampus,
552 GeoJSON, analitik. 100% JSON statis, tanpa API key.

- 🌐 Situs: https://rizuku-v2.github.io/iki-api-id/
- 📖 OpenAPI: https://rizuku-v2.github.io/iki-api-id/openapi.json
- 📦 Rilis: https://github.com/rizuku-v2/iki-api-id/releases/latest

## Halaman

- [[Roadmap]] — arah 2027: DOB watch, sisa desa tak-terpetakan, akreditasi kampus
- [[Arsitektur]] — scrape → build → validate → deploy; format shard; SDK
- [[Operasional-Pipeline]] — jadwal sync, enrich, overlay, darurat upstream-mati

## Kontribusi cepat

1. Butuh data baru? Buka [issue](https://github.com/rizuku-v2/iki-api-id/issues) label `data`.
2. Bug SDK/situs? Issue label `bug` + langkah reproduksi.
3. Pull request ke `main` — CI (`test`, `build-sample`) wajib hijau.

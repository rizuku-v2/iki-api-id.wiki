# Operasional Pipeline

## Jadwal rutin

| Workflow | Kapan | Fungsi |
|---|---|---|
| `sync-national.yml` (jadwal) | Bulanan (cron tgl 1) | **national-enriched 38 provinsi otomatis** (cron tak punya inputs → resolve step paksa overlay agar GPS tak terhapus) |
| `sync-national.yml` (`national-index`) | Manual | Scrape segar + build + deploy Pages + rilis `latest` TANPA overlay (GPS nol — hanya untuk darurat) |
| `sync-national.yml` (`national-enriched`) | Manual pasca-enrich | Sama + merge tarball `prov-*` (default: 38 provinsi) |
| `enrich-rolling.yml` | Manual per provinsi | GPS/detail per sekolah → rilis `prov-{kode}` |
| `health-monitor.yml` | Harian 00:00 UTC | Probe upstream + smoke Pages |
| CI + Preview Check | Tiap push `main` | doctor, 61 test, build sampel (tanpa deploy) |

## Menambah enrich provinsi baru

1. Actions → `enrich-rolling.yml` → Run → `province_code` (mis. `040000`).
2. Tunggu success → tarball `enriched-regencies-{kode}.tar.gz` di rilis `prov-{kode}`.
3. Actions → `sync-national.yml` → mode `national-enriched`, tambah kode ke daftar.

## Aturan main bersamaan

- Satu provinsi, satu enrich dalam satu waktu (diantrekan otomatis per provinsi).
- Jangan jalankan enrich saat sync nasional berjalan: overlay mengunduh
  tarball yang sedang di-upload ulang bisa gagal (ada retry 3x, lalu lewati
  dengan WARN; GPS provinsi itu kosong di build tersebut).
- Publish gagal bila ada kab hilang (gate kelengkapan). Lihat log
  `HILANG:` lalu trigger ulang provinsi itu; jangan bypass gate.

## Darurat: upstream mati/berubah

1. Cek `health-monitor` log + `npm run probe` lokal.
2. Scrape selalu punya fallback: seed kampus CSV, seed desa cahyadsn/edwardsamuel.
3. Jangan disable quality gate — biarkan merah sampai data benar.
4. Insiden > 24 jam: pin rilis `latest` terakhir yang bagus (jangan overwrite).

## Cache & artefak

- Cache Actions: baseline diff + enrich per-provinsi (hemat re-scrape).
- `data/baselines/` tidak di-track git (22MB+, diregenerasi tiap build; CI
  pakai cache, klon segar mulai dari diff "semua baru" lalu normal).
- Artefak shard mentah: retensi 3 hari (debug saja, bukan sumber kebenaran).

# Dokumentasi Detail Source Code Project Banjir

Dokumen ini menjelaskan modul banjir sampai tingkat file, fungsi, blok logika, query, alur data, dan operasi production. Baca berurutan jika belum mengenal project.

## Daftar dokumen

1. [Peta project dan alur end-to-end](01-peta-project.md)
2. [Backend entrypoint dan konfigurasi](02-backend-entrypoint-config.md)
3. [Subscriber MQTT dan normalisasi data](03-mqtt-subscriber.md)
4. [API flood utama](04-api-flood.md)
5. [API public dan research](05-api-public-research.md)
6. [Database dan format data](06-database.md)
7. [Frontend dan alur request](07-frontend.md)
8. [Testing, PM2, dan troubleshooting](08-testing-pm2.md)
9. [Panduan mengubah dan menambah fitur](09-modifikasi.md)

## Cara membaca dokumentasi source code

Penomoran baris merujuk pada source code saat dokumentasi ini dibuat. Jika kode berubah, gunakan nama fungsi dan blok kode sebagai acuan utama, lalu perbarui nomor baris.

Setiap penjelasan membedakan:

- **Tujuan**: mengapa blok tersebut ada.
- **Input**: data yang dibaca.
- **Proses**: transformasi/query yang dilakukan.
- **Output**: nilai return atau respons HTTP.
- **Catatan perubahan**: risiko ketika kode dimodifikasi.

## Sumber utama

| Komponen | File |
|---|---|
| Flask entrypoint | [`backend/app.py`](../../backend/app.py) |
| Konfigurasi | [`backend/config.py`](../../backend/config.py) |
| MQTT subscriber | [`backend/kirimesp/ambildata.py`](../../backend/kirimesp/ambildata.py) |
| API utama | [`backend/api/flood.py`](../../backend/api/flood.py) |
| API public | [`backend/api/flood_public.py`](../../backend/api/flood_public.py) |
| API research | [`backend/api/flood_research.py`](../../backend/api/flood_research.py) |
| Koneksi database | [`backend/database/db.py`](../../backend/database/db.py) |
| Halaman frontend | [`frontend/app/lingkungan/page.tsx`](../../frontend/app/lingkungan/page.tsx) |
| Tampilan lokasi banjir alternatif | [`frontend/app/components/flood/FloodLocationView.tsx`](../../frontend/app/components/flood/FloodLocationView.tsx) |
| Modal laporan bulanan | [`frontend/app/components/flood/FloodDownloadModal.tsx`](../../frontend/app/components/flood/FloodDownloadModal.tsx) |

> Jangan menyalin credential dari `.env` ke dokumentasi. Gunakan nama variabel dan placeholder.
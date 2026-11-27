# Panduan modifikasi dan penambahan fitur

## Menambah field sensor

1. Tentukan nama dan unit field payload.
2. Simpan ke kolom resmi atau `raw_payload`.
3. Tambahkan alias di `_enrich_row()` jika frontend membutuhkannya.
4. Perbarui tipe TypeScript dan mapping chart/table/export.
5. Tambahkan test untuk payload dan response.

## Menambah lokasi

1. Tambahkan topic dan mapping di `ambildata.py`.
2. Tambahkan validasi di API public/research.
3. Tambahkan node/default location di frontend.
4. Pastikan database menerima nilai lokasi.
5. Uji latest, recent, history, stream, research, dan export.

## Mengubah threshold status

Ubah secara konsisten di `ambildata.py`, `frontend/app/lingkungan/page.tsx`, komponen UI lain, dokumentasi, dan test. Tambahkan test boundary untuk nilai tepat 125 dan 145 serta nilai di sekitarnya.

## Mengubah API research

Pertahankan Bearer token, parameterized query, batas limit, response error yang tidak membocorkan detail database, dan test akses tanpa token. Jika perlu endpoint latest research, buat endpoint terpisah dengan `ORDER BY timestamp DESC, id DESC LIMIT 1` agar makna `/readings` historis tidak berubah.

## Sebelum pull request

```bash
python -m unittest discover -s backend/tests -p 'test_flood*.py' -v
cd frontend
npm run lint
npm run build
```
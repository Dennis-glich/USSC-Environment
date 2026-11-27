# Penjelasan API flood utama

File: `backend/api/flood.py`.

## `_enrich_row(r)`

Membaca `raw_payload`, lalu menambahkan field sensor yang belum ada pada row database, seperti `ph`, `suhu_air`, dan `suhu_udara`. Alias suhu disinkronkan agar frontend lama dan baru dapat memakai data yang sama. JSON rusak tidak menggagalkan row utama, tetapi akibatnya field tambahan tidak muncul.

## `get_latest_from_database(location)`

Untuk lokasi valid, query mengambil satu baris dengan `ORDER BY id DESC LIMIT 1`. Untuk lokasi kosong, query dijalankan untuk `lidah` dan `ketintang`, kemudian dibungkus menjadi object ringkasan. Koneksi dan cursor ditutup sebelum return.

Catatan: `id` dianggap urutan terbaru. Jika timestamp dapat masuk tidak berurutan, gunakan `ORDER BY timestamp DESC, id DESC` secara konsisten.

## `GET /api/flood`

Endpoint mencoba database dahulu. Jika tersedia, response memiliki `source: database`. Jika database gagal/kosong, endpoint memakai cache MQTT dengan `source: memory`. Fallback memory hilang saat process restart.

## `GET /api/flood/latest`

Fast-check satu lokasi. Endpoint ini mengambil satu record paling akhir dan cocok untuk mendapatkan data terbaru. Parameter `location` default implementasi adalah `ketintang`; client sebaiknya selalu mengirim lokasi eksplisit.

## `GET /api/flood/recent`

Mengambil titik chart, melakukan enrichment, normalisasi nama field, pembulatan angka, dan mengembalikan `latest_id`. Frontend dapat memakai `latest_id` untuk mengetahui record baru.

## `GET /api/flood/stream`

SSE membuat queue berkapasitas 30 per client. Initial cache dikirim saat connect, data MQTT dikirim berikutnya, dan heartbeat `: ping` dikirim setiap 15 detik tanpa data. `finally` menghapus queue saat disconnect. Header `X-Accel-Buffering: no` diperlukan di belakang Nginx.

## `GET /api/flood/history`

Parameter `location`, `limit` (1–200), dan `interval`. Mode `raw` mengambil record mentah dan mengurutkan descending. Mode selain `raw` mengelompokkan bucket 10 menit, menghitung rata-rata sensor, dan menjumlahkan hujan.

## Export

Export banjir berada di `backend/api/export.py`, bukan seluruhnya di `flood.py`. Endpoint tersebut menghasilkan CSV periode `today` atau `monthly`; nama kolom CSV digunakan pengguna dan Excel, jadi ubah dengan hati-hati.
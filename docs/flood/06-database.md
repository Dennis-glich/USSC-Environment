# Database dan format data

## Koneksi

`backend/database/db.py` memiliki `get_connection()`, yang membuat koneksi baru menggunakan `Config.DB_*`. API harus menutup cursor dan connection di jalur normal maupun error.

## Tabel `flood_data`

| Kolom | Makna |
|---|---|
| `id` | primary key auto increment |
| `lokasi` | `lidah` atau `ketintang` |
| `water_level` | nilai `jarak` sensor |
| `air_temp` | suhu udara |
| `soil_moisture` | kelembapan tanah |
| `rain_intensity` | intensitas hujan |
| `panel_temp` / `panel_humidity` | kondisi panel |
| `status` | status kondisi |
| `raw_payload` | JSON MQTT sebagai text |
| `timestamp` | waktu record dibuat |

## Alias API

`water_level` dapat muncul sebagai `jarak` atau `water`; `air_temp` sebagai `suhu_udara` atau `temp`; `soil_moisture` sebagai `soil`; dan `rain_intensity` sebagai `rain`. Pertahankan alias saat migrasi bertahap.

## Query dan indeks

Nilai user harus menjadi parameter driver `%s`; jangan menggabungkan string mentah. Pantau indeks pada `lokasi`, `timestamp`, dan kombinasi yang sering dipakai karena tabel menerima data berkala. Backup sebelum perubahan schema atau penghapusan data produksi.
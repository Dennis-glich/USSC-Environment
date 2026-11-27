# API public dan research

## `backend/api/flood_public.py`

`_public_row()` memilih field yang aman dan sengaja tidak mengembalikan `raw_payload`.

`GET /api/public/flood/latest` memvalidasi `location`, mengambil satu baris terbaru, melakukan enrichment, dan mengembalikan field terpilih. Lokasi invalid menghasilkan `400`; error database menghasilkan `503`.

`GET /api/public/flood/history` membatasi `hours` pada 1–168 dan `limit` pada 1–100. Query mengelompokkan data per jam: rata-rata untuk sensor dan sum untuk intensitas hujan. Tujuannya mengurangi beban serta mencegah raw telemetry terbuka ke publik.

## `backend/api/flood_research.py`

### `_authorized()`

Membaca `FLOOD_RESEARCH_API_KEY`. Jika kosong, response `503`. Header harus:

```http
Authorization: Bearer TOKEN
```

`hmac.compare_digest` digunakan untuk perbandingan token yang lebih aman.

### `_parse_datetime(value, name)`

Menerima ISO-8601, termasuk akhiran `Z`, kemudian menormalkan datetime untuk query database. Format salah menghasilkan `400`.

### `GET /api/v1/flood/readings`

Parameter: `location` (`lidah`/`ketintang`), `start`, `end`, `limit` 1–10000, dan `include_raw=true`. Kondisi `start > end` ditolak. Query dibangun dari `clauses` dan `params`; nilai user tetap memakai placeholder `%s`.

### Bug `DATE_FORMAT`

Pada kombinasi f-string dan `mysql.connector`, penggunaan format `%` dapat menghasilkan `ProgrammingError: Not enough parameters for the SQL statement`. Jika muncul, gunakan `CAST(timestamp AS CHAR) AS timestamp` atau escaping yang sesuai driver, lalu restart PM2.

### Urutan data

Implementasi research mengurutkan `ASC`, sehingga `data[-1]` adalah data terbaru dari hasil query tersebut. Endpoint ini adalah API historis, bukan endpoint latest. Untuk data terbaru gunakan `/api/flood/latest?location=...`, atau buat endpoint research latest dengan `ORDER BY timestamp DESC, id DESC LIMIT 1`.
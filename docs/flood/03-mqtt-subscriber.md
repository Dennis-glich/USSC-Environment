# Penjelasan subscriber MQTT

File: `backend/kirimesp/ambildata.py`.

## State global

`LATEST_FLOOD_DATA` menyimpan payload terakhir setiap lokasi. `FLOOD_LOCK` mencegah thread Flask/SSE membaca saat callback MQTT sedang menulis. `FLOOD_LISTENERS` berisi `queue.Queue` milik koneksi SSE dan memakai lock terpisah.

## Register, unregister, dan broadcast

`register_flood_listener(q)` menambahkan queue. `unregister_flood_listener(q)` menghapus queue saat client disconnect. `broadcast_flood_data(data)` memasukkan data ke semua queue; jika queue penuh, item paling lama dibuang agar client lambat tidak menghentikan callback MQTT.

## `on_flood_connect(...)`

Saat `rc == 0`, client subscribe ke dua topic dengan QoS 0. Topic dibaca dari `Config`, sehingga perubahan topic tidak memerlukan perubahan source code.

## `save_flood_to_db(location, data, raw_payload)`

### Throttle

`LAST_FLOOD_DB_SAVE` menyimpan waktu tulis terakhir per lokasi. Jika selisih kurang dari satu detik, pesan tidak disimpan. Cache dan SSE tetap diperbarui.

### Mapping field

| Input | Kolom |
|---|---|
| `jarak` | `water_level` |
| `suhu_udara`, fallback `suhu_air_1` | `air_temp` |
| `soil` | `soil_moisture` |
| `rain` | `rain_intensity` |
| `temp_panel` | `panel_temp` |
| `hum_panel` | `panel_humidity` |
| seluruh JSON | `raw_payload` |

Semua angka dikonversi ke `float`. Payload nonnumerik dapat memicu exception.

### Status

Jika `status` kosong: `0 < jarak <= 125` menjadi `DARURAT`; `125 < jarak <= 145` menjadi `WASPADA`; selain itu `NORMAL`. Status `BAHAYA` dinormalisasi menjadi `DARURAT`, dan `AMAN` menjadi `NORMAL`.

## `on_flood_message(client, userdata, msg)`

1. Decode payload UTF-8.
2. Parse JSON menjadi dictionary.
3. Sinkronkan alias `suhu_air`/`suhu_air_2` dan `suhu_udara`/`suhu_air_1`.
4. Cocokkan topic dengan lokasi.
5. Tulis cache dalam `FLOOD_LOCK`.
6. Broadcast ke listener SSE.
7. Simpan ke database.

Kesalahan parsing ditangkap dan dicetak sebagai `[MQTT-Flood] Kesalahan parsing pesan`.

## `start_flood_subscriber()`

Fungsi ini idempotent dalam satu process. Client Paho dibuat dengan dukungan v1/v2, diberi credential, TLS diaktifkan untuk port 8883, lalu `connect()` dan `loop_start()` dipanggil.

## Risiko deployment

PM2 cluster atau beberapa worker dapat membuat client MQTT sendiri. Gunakan satu process subscriber atau pisahkan subscriber menjadi service khusus jika ingin scaling API.
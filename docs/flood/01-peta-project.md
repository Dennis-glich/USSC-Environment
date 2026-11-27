# Peta project dan alur end-to-end

## Struktur yang relevan

```text
USSC/
├── backend/
│   ├── app.py                         # membuat Flask dan mendaftarkan API
│   ├── config.py                      # membaca environment
│   ├── api/
│   │   ├── flood.py                   # API internal dashboard + SSE
│   │   ├── flood_public.py            # API aman untuk publik
│   │   └── flood_research.py          # API penelitian bertoken
│   ├── database/db.py                 # koneksi MariaDB/MySQL
│   └── kirimesp/ambildata.py          # MQTT subscriber dan writer database
├── frontend/
│   └── app/lingkungan/page.tsx        # dashboard banjir/lingkungan
└── docs/flood/                        # dokumentasi ini
```

## Alur data

```text
ESP32
  -> MQTT broker (TLS 8883)
  -> on_flood_message()
  -> normalisasi JSON dan pemetaan lokasi
  -> cache LATEST_FLOOD_DATA
  -> broadcast SSE
  -> save_flood_to_db()
  -> tabel flood_data
  -> Flask API
  -> frontend
```

## Urutan startup

1. PM2 menjalankan `backend/app.py`.
2. `app.py` memasukkan root/backend ke `sys.path`.
3. `Config` membaca `.env`.
4. Blueprint API di-import dan didaftarkan.
5. `start_background_workers()` memulai subscriber MQTT banjir.
6. Worker AirGradient juga dicoba, tetapi bukan bagian inti banjir.
7. Flask listen pada `HOST:PORT`, umumnya `0.0.0.0:5000`.

## Dua sumber data API

- Endpoint `/api/flood/*` membaca database untuk histori/latest, dan memakai cache MQTT untuk stream.
- Endpoint `/api/v1/flood/readings` selalu membaca database, dilindungi `FLOOD_RESEARCH_API_KEY`.

## Istilah penting

- `location`: key internal `lidah` atau `ketintang`.
- `jarak`: jarak yang dibaca sensor ultrasonik; semakin kecil berarti muka air semakin dekat dan lebih kritis.
- `raw_payload`: JSON asli dari MQTT yang disimpan sebagai teks.
- `status`: status ternormalisasi (`NORMAL`, `WASPADA`, `DARURAT`).
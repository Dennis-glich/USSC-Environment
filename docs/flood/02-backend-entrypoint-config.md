# Penjelasan backend entrypoint dan konfigurasi

## `backend/app.py`

### Import dan resolusi path

`os`, `sys`, dan `Path` dipakai untuk memastikan modul dapat di-import baik ketika file dijalankan sebagai `python backend/app.py` maupun oleh Gunicorn/PM2. `BASE_DIR` menunjuk ke `backend/`, sedangkan `PROJECT_ROOT` menunjuk ke root `USSC/`; keduanya dimasukkan ke `sys.path`.

### Import blueprint

Blok `try/except ImportError` mencoba import `backend.api.*` dan fallback `api.*`. Jangan menghapus salah satu gaya tanpa memastikan cara deployment selalu menjalankan module dari root yang sama.

### Flask, konfigurasi, dan CORS

```python
app = Flask(__name__)
app.config.from_object(Config)
```

Baris pertama membuat aplikasi. Baris kedua menyalin atribut class `Config` menjadi konfigurasi Flask, termasuk database, MQTT, secret, dan API research. CORS membatasi origin browser; CORS bukan autentikasi.

### Registrasi blueprint

`app.register_blueprint(flood_bp)` mengaktifkan route `/api/flood/*`. Tanpa registrasi ini, decorator di `flood.py` tidak membuat endpoint tersedia.

### Background worker

`start_background_workers()` memanggil `start_flood_subscriber()`. Karena subscriber memakai `loop_start()`, Flask tidak menunggu loop MQTT secara blocking.

Perhatian production: satu process subscriber sebaiknya digunakan. PM2 cluster atau banyak worker dapat membuat banyak subscriber dan menulis duplikasi.

### Health check

`GET /health` hanya membuktikan proses Flask hidup, bukan database atau MQTT.

## `backend/config.py`

### Urutan `.env`

1. `backend/.env` jika ada.
2. root `.env`.
3. mekanisme default `load_dotenv()`.

Ini penting saat debugging PM2: file `.env` yang diedit mungkin bukan file yang dipakai proses.

### Konfigurasi banjir

| Variabel | Fungsi |
|---|---|
| `MQTT_BROKER` | host broker |
| `MQTT_TCP_PORT` | port MQTT; 8883 berarti TLS |
| `MQTT_FLOOD_USERNAME` / `MQTT_FLOOD_PASSWORD` | credential subscriber |
| `MQTT_TOPIC_FLOOD_LW` | topic Lidah Wetan |
| `MQTT_TOPIC_FLOOD_KT` | topic Ketintang |
| `FLOOD_RESEARCH_API_KEY` | token API penelitian |
| `DB_HOST`, `DB_PORT` | alamat database |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD` | database dan credential |

Jangan mengandalkan default credential source code untuk production. Gunakan environment service PM2.
# Dokumentasi Project Pemantauan Banjir USSC UNESA

> Dokumentasi utama modul pemantauan banjir dan lingkungan pada **Smart Sustainability Campus (USSC) Universitas Negeri Surabaya**.

Dokumen ini menjelaskan tujuan project, arsitektur sistem, alur data, struktur kode, cara menjalankan aplikasi, API yang tersedia, serta contoh kode agar developer baru dapat memahami dan mengembangkan sistem dengan lebih cepat.

Untuk penjelasan sampai tingkat fungsi dan blok kode, lihat [Dokumentasi Detail Source Code Project Banjir](./docs/flood/README.md).

---

## Daftar Isi

- [1. Gambaran Umum](#1-gambaran-umum)
- [2. Tujuan Sistem](#2-tujuan-sistem)
- [3. Fitur Utama](#3-fitur-utama)
- [4. Teknologi yang Digunakan](#4-teknologi-yang-digunakan)
- [5. Arsitektur Sistem](#5-arsitektur-sistem)
- [6. Alur Data](#6-alur-data)
- [7. Lokasi dan Topic MQTT](#7-lokasi-dan-topic-mqtt)
- [8. Parameter Sensor](#8-parameter-sensor)
- [9. Status Kondisi Banjir](#9-status-kondisi-banjir)
- [10. Struktur Project](#10-struktur-project)
- [11. Persiapan Environment](#11-persiapan-environment)
- [12. Menjalankan Project](#12-menjalankan-project)
- [13. Contoh Payload MQTT](#13-contoh-payload-mqtt)
- [14. Contoh Kode Backend](#14-contoh-kode-backend)
- [15. API Banjir](#15-api-banjir)
- [16. Contoh Kode Frontend](#16-contoh-kode-frontend)
- [17. Pengujian MQTT](#17-pengujian-mqtt)
- [18. Troubleshooting](#18-troubleshooting)
- [19. Keamanan](#19-keamanan)
- [20. Dokumentasi Lanjutan](#20-dokumentasi-lanjutan)

---

## 1. Gambaran Umum

Project Pemantauan Banjir USSC adalah sistem Internet of Things (IoT) untuk memantau kondisi lingkungan dan potensi banjir di area kampus UNESA.

Data dari sensor yang terhubung ke ESP32 dikirim melalui MQTT. Backend Flask menerima dan menormalisasi data, menyimpannya ke MariaDB, lalu menyediakan data tersebut melalui REST API dan Server-Sent Events (SSE). Dashboard Next.js menampilkan kondisi sensor, status banjir, grafik histori, dan laporan data.

Lokasi pemantauan utama:

- **Lidah Wetan**
- **Ketintang**

> Nilai `jarak` pada sistem adalah jarak antara sensor ultrasonik dan permukaan air. Semakin kecil nilainya, semakin dekat permukaan air ke sensor dan semakin kritis kondisinya.

---

## 2. Tujuan Sistem

Sistem ini dibuat untuk:

1. Memantau kondisi lingkungan kampus secara berkala.
2. Mendeteksi peningkatan risiko banjir lebih awal.
3. Menyimpan histori pembacaan sensor untuk analisis.
4. Menampilkan data dari beberapa lokasi dalam satu dashboard.
5. Menyediakan API untuk dashboard dan aplikasi lain.
6. Memudahkan pengunduhan data untuk laporan atau penelitian.

---

## 3. Fitur Utama

| Fitur | Deskripsi |
|---|---|
| Monitoring real-time | Data sensor terbaru ditampilkan di dashboard. |
| Multi-lokasi | Mendukung lokasi Lidah Wetan dan Ketintang. |
| Status banjir | Data diklasifikasikan menjadi `NORMAL`, `WASPADA`, atau `DARURAT`. |
| Histori sensor | Data dapat ditampilkan dalam bentuk tabel dan grafik. |
| Streaming SSE | Data baru dapat dikirim ke browser tanpa polling manual. |
| Penyimpanan database | Data telemetri disimpan dalam tabel `flood_data`. |
| Export data | Data banjir dapat diunduh untuk kebutuhan laporan. |
| Data cuaca | Dashboard dapat menampilkan data cuaca Surabaya dari Open-Meteo. |

---

## 4. Teknologi yang Digunakan

| Komponen | Teknologi |
|---|---|
| Perangkat lapangan | ESP32 dan sensor lingkungan |
| Protokol komunikasi | MQTT over TLS |
| MQTT Broker | EMQX |
| Backend | Python, Flask |
| Database | MariaDB/MySQL |
| Frontend | Next.js, React, TypeScript |
| Grafik | Chart.js atau komponen grafik frontend |
| Real-time browser | Server-Sent Events (SSE) |
| Data cuaca | Open-Meteo |

---

## 5. Arsitektur Sistem

```text
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚ ESP32 + Sensor       â”‚
â”‚ - Ultrasonik         â”‚
â”‚ - Suhu               â”‚
â”‚ - pH                 â”‚
â”‚ - Kelembaban tanah   â”‚
â”‚ - Rain gauge         â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
           â”‚ MQTT TLS
           â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚ EMQX MQTT Broker     â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
           â”‚ Subscribe topic lokasi
           â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚ Flask Backend                â”‚
â”‚ backend/kirimesp/ambildata.pyâ”‚
â”‚                             â”‚
â”‚ Cache + normalisasi data    â”‚
â”‚ Simpan ke MariaDB           â”‚
â”‚ REST API + SSE              â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”˜
           â”‚          â”‚
           â–¼          â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”  â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚ MariaDB        â”‚  â”‚ Next.js Dashboard  â”‚
â”‚ flood_data     â”‚  â”‚ Grafik dan status  â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜  â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

### Komponen penting

- `backend/app.py` mendaftarkan blueprint API dan menjalankan subscriber MQTT sebagai background worker.
- `backend/kirimesp/ambildata.py` menerima pesan MQTT, menormalisasi payload, memperbarui cache, mengirim event SSE, dan menyimpan data ke database.
- `backend/api/flood.py` menyediakan endpoint data banjir, histori, streaming, dan export.
- `frontend/app/lingkungan/page.tsx` menampilkan dashboard lokasi banjir.

---

## 6. Alur Data

Satu pesan sensor diproses melalui tahapan berikut:

1. ESP32 membuat payload JSON.
2. Payload dikirim ke topic MQTT sesuai lokasi.
3. Backend melakukan subscribe ke topic lokasi.
4. Backend memvalidasi dan menormalisasi payload.
5. Topic diterjemahkan menjadi key lokasi `lidah` atau `ketintang`.
6. Data terbaru disimpan pada cache in-memory.
7. Data dikirim ke client SSE yang sedang aktif.
8. Data disimpan ke tabel `flood_data`.
9. Frontend mengambil data melalui API atau SSE.

Database menggunakan pembatasan penyimpanan maksimal satu record per detik untuk setiap lokasi agar database tidak terlalu cepat penuh, tetapi data real-time tetap tersedia melalui cache dan SSE.

---

## 7. Lokasi dan Topic MQTT

| Lokasi | Key API | Topic MQTT default |
|---|---|---|
| Lidah Wetan | `lidah` | `unesa/flows/lidahwetan` |
| Ketintang | `ketintang` | `unesa/flows/ketintang` |

Contoh request berdasarkan lokasi:

```text
GET /api/flood/latest?location=lidah
GET /api/flood/latest?location=ketintang
```

---

## 8. Parameter Sensor

| Parameter | Contoh field | Satuan | Keterangan |
|---|---|---:|---|
| Jarak/level air | `jarak` | cm | Jarak sensor ultrasonik ke permukaan air. |
| Suhu udara | `suhu_udara` | Â°C | Suhu udara di sekitar stasiun. |
| Suhu air | `suhu_air` | Â°C | Suhu air atau genangan. |
| Kelembaban tanah | `soil` | % | Kadar kelembaban tanah. |
| Curah hujan | `rain` | mm/jam | Intensitas hujan. |
| pH air | `ph` | pH | Tingkat keasaman air. |
| Suhu panel | `temp_panel` | Â°C | Suhu di dalam panel perangkat. |
| Kelembaban panel | `hum_panel` | % | Kelembaban di dalam panel perangkat. |
| Status | `status` | - | Status eksplisit dari perangkat, jika tersedia. |

---

## 9. Status Kondisi Banjir

Jika payload tidak menyertakan `status`, backend menentukan status berdasarkan nilai `jarak`:

| Nilai `jarak` | Status | Makna |
|---:|---|---|
| `0 < jarak <= 125` | `DARURAT` | Permukaan air sangat dekat dengan sensor. |
| `125 < jarak <= 145` | `WASPADA` | Permukaan air meningkat dan perlu dipantau. |
| Selain nilai tersebut | `NORMAL` | Kondisi berada di luar ambang waspada. |

Jika perangkat mengirimkan `status`, nilai eksplisit tersebut diprioritaskan setelah dinormalisasi. Alias `BAHAYA` dipetakan menjadi `DARURAT`, sedangkan `AMAN` dipetakan menjadi `NORMAL`.

Contoh logika status:

```python
def determine_status(water_distance):
    if water_distance > 0 and water_distance <= 125:
        return "DARURAT"
    if water_distance <= 145:
        return "WASPADA"
    return "NORMAL"
```

> Apabila ambang batas diubah, perbarui secara konsisten pada subscriber backend, frontend, dokumentasi, dan test.

---

## 10. Struktur Project

```text
USSC/
â”œâ”€â”€ backend/
â”‚   â”œâ”€â”€ api/
â”‚   â”‚   â”œâ”€â”€ flood.py              # API banjir utama
â”‚   â”‚   â”œâ”€â”€ flood_public.py       # API publik banjir
â”‚   â”‚   â””â”€â”€ flood_research.py     # API penelitian banjir
â”‚   â”œâ”€â”€ database/
â”‚   â”‚   â”œâ”€â”€ db.py                 # Koneksi database
â”‚   â”‚   â””â”€â”€ schema.sql            # Skema database
â”‚   â”œâ”€â”€ kirimesp/
â”‚   â”‚   â””â”€â”€ ambildata.py          # Subscriber MQTT banjir
â”‚   â”œâ”€â”€ app.py                    # Entrypoint Flask
â”‚   â”œâ”€â”€ config.py                 # Konfigurasi environment
â”‚   â””â”€â”€ requirements.txt          # Dependensi Python
â”œâ”€â”€ frontend/
â”‚   â””â”€â”€ app/
â”‚       â”œâ”€â”€ lingkungan/page.tsx   # Halaman monitoring banjir
â”‚       â””â”€â”€ components/flood/     # Komponen visualisasi banjir
â”œâ”€â”€ docs/
â”‚   â”œâ”€â”€ README.md                 # Indeks dokumentasi developer
â”‚   â”œâ”€â”€ flood/                    # Dokumentasi detail source code
â”‚   â””â”€â”€ DOKUMENTASI-PROJECT-BANJIR.md
â”œâ”€â”€ .env.example                  # Template konfigurasi
â”œâ”€â”€ API.md                       # Referensi API project
â””â”€â”€ flood.md                     # Dokumentasi teknis modul banjir
```

---

## 11. Persiapan Environment

### Backend

Buat environment virtual Python jika diperlukan:

```bash
cd C:\Users\Acer\Downloads\ussc_source_clean\USSC
python -m venv .venv
```

Aktifkan environment pada Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Instal dependensi:

```bash
pip install -r backend/requirements.txt
```

### Frontend

Pastikan Node.js sudah terpasang, kemudian jalankan:

```bash
cd C:\Users\Acer\Downloads\ussc_source_clean\USSC\frontend
npm install
```

---

## 12. Menjalankan Project

### Menjalankan backend

```bash
cd C:\Users\Acer\Downloads\ussc_source_clean\USSC\backend
python app.py
```

Backend Flask secara default tersedia pada:

```text
http://localhost:5000
```

### Menjalankan frontend

Pada terminal lain:

```bash
cd C:\Users\Acer\Downloads\ussc_source_clean\USSC\frontend
npm run dev
```

Frontend Next.js biasanya tersedia pada:

```text
http://localhost:3000
```

Halaman monitoring utama:

```text
http://localhost:3000/lingkungan
http://localhost:3000/ketintang
```

Port aktual dapat berbeda sesuai konfigurasi project atau proses deployment.

---

## 13. Contoh Payload MQTT

Contoh payload minimal yang dapat dikirim oleh ESP32:

```json
{
  "jarak": 130.5,
  "suhu_udara": 29.8,
  "suhu_air": 27.2,
  "soil": 65.0,
  "rain": 2.5,
  "ph": 7.1,
  "temp_panel": 31.4,
  "hum_panel": 70.0,
  "status": "WASPADA"
}
```

Publish ke lokasi Ketintang:

```text
Topic: unesa/flows/ketintang
```

Publish ke lokasi Lidah Wetan:

```text
Topic: unesa/flows/lidahwetan
```

---

## 14. Contoh Kode Backend

### 14.1 Menerima pesan MQTT

Implementasi aktual berada di `backend/kirimesp/ambildata.py`. Secara ringkas, alurnya seperti berikut:

```python
def on_flood_message(client, userdata, msg):
    payload = msg.payload.decode("utf-8")
    data = json.loads(payload)

    if msg.topic == Config.MQTT_TOPIC_FLOOD_LW:
        location = "lidah"
    elif msg.topic == Config.MQTT_TOPIC_FLOOD_KT:
        location = "ketintang"
    else:
        return

    with FLOOD_LOCK:
        LATEST_FLOOD_DATA[location] = data
        LATEST_FLOOD_DATA["last_updated"] = time.time()

    broadcast_flood_data(get_latest_flood_data())
    save_flood_to_db(location, data, raw_payload=payload)
```

### 14.2 Menentukan status dan menyimpan data

```python
water = float(data.get("jarak", 0) or 0)
status = data.get("status")

if not status:
    if 0 < water <= 125:
        status = "DARURAT"
    elif water <= 145:
        status = "WASPADA"
    else:
        status = "NORMAL"

cursor.execute(
    """
    INSERT INTO flood_data
      (lokasi, water_level, air_temp, soil_moisture,
       rain_intensity, status, raw_payload)
    VALUES (%s, %s, %s, %s, %s, %s, %s)
    """,
    (location, water, air_temp, soil, rain, status, raw_payload),
)
```

### 14.3 Membuat endpoint Flask sederhana

```python
@flood_bp.route("/flood/latest", methods=["GET"])
def get_flood_latest():
    location = request.args.get("location", "ketintang").lower()
    data = get_latest_from_database(location)

    return jsonify({
        "status": "success",
        "source": "database",
        "data": data,
    })
```

---

## 15. API Banjir

Base URL development:

```text
http://localhost:5000/api
```

| Method | Endpoint | Parameter | Fungsi |
|---|---|---|---|
| `GET` | `/flood` | `location` opsional | Mengambil status/data banjir terbaru. |
| `GET` | `/flood/latest` | `location` | Mengambil satu pembacaan terbaru. |
| `GET` | `/flood/recent` | `location`, `limit`, `hours`, `interval` | Mengambil data terbaru untuk grafik. |
| `GET` | `/flood/history` | `location`, `limit`, `interval` | Mengambil histori teragregasi atau raw. |
| `GET` | `/flood/history/today` | - | Mengambil histori hari berjalan. |
| `GET` | `/flood/stream` | - | Streaming data melalui SSE. |
| `GET` | `/flood/export` | `location`, `period`, `year`, `month` | Mengunduh laporan data. |
| `GET` | `/public/flood/latest` | `location` | Data terbaru untuk penggunaan publik. |
| `GET` | `/public/flood/history` | `location`, `hours`, `limit` | Histori publik teragregasi. |
| `GET` | `/v1/flood/readings` | Filter waktu/lokasi | API penelitian dengan bearer token. |

### Contoh request

```bash
curl "http://localhost:5000/api/flood/latest?location=ketintang"
curl "http://localhost:5000/api/flood/recent?location=lidah&limit=10"
curl "http://localhost:5000/api/flood/history?location=ketintang&interval=10m&limit=25"
curl -OJ "http://localhost:5000/api/flood/export?location=ketintang&period=today"
```

### Contoh response

```json
{
  "status": "success",
  "source": "database",
  "data": {
    "id": 1420,
    "lokasi": "ketintang",
    "jarak": 130.5,
    "suhu_udara": 29.8,
    "soil": 65.0,
    "rain": 2.5,
    "status": "WASPADA",
    "timestamp": "2026-11-27 11:45:00"
  }
}
```

### Menggunakan SSE di browser

```javascript
const eventSource = new EventSource("/api/flood/stream");

eventSource.onmessage = (event) => {
  const result = JSON.parse(event.data);
  console.log("Data banjir terbaru:", result);
};

eventSource.onerror = () => {
  console.warn("Koneksi streaming terputus");
};
```

---

## 16. Contoh Kode Frontend

Contoh pengambilan data terbaru pada React/Next.js:

```tsx
const fetchFloodData = async (location: string) => {
  const response = await fetch(
    `/api/flood/latest?location=${location}`,
    { cache: "no-store" },
  );

  if (!response.ok) {
    throw new Error("Gagal mengambil data banjir");
  }

  const result = await response.json();
  return result.data;
};
```

Contoh mengambil data grafik 24 jam dengan interval satu menit:

```tsx
const query = new URLSearchParams({
  location: "ketintang",
  hours: "24",
  interval: "1m",
  limit: "30",
});

const response = await fetch(`/api/flood/recent?${query}`, {
  cache: "no-store",
});

const result = await response.json();
const chartData = result.data ?? [];
```

Dashboard menggunakan data tersebut untuk menampilkan status, kartu metrik, grafik tren, tabel histori, dan tombol export.

---

## 17. Pengujian MQTT

Gunakan publisher berikut untuk menguji backend tanpa perangkat ESP32. Ganti placeholder broker dan password menggunakan nilai lokal yang tidak ditulis ke repository.

```python
import json
import ssl
import time
import paho.mqtt.client as mqtt

BROKER = "MQTT_BROKER_HOST"
PORT = 8883
USERNAME = "MQTT_USERNAME"
PASSWORD = "MQTT_PASSWORD"
TOPIC = "unesa/flows/ketintang"

client = mqtt.Client()
client.username_pw_set(USERNAME, PASSWORD)
client.tls_set(cert_reqs=ssl.CERT_REQUIRED)
client.connect(BROKER, PORT, 60)

payload = {
    "jarak": 130,
    "suhu_udara": 30,
    "suhu_air": 27,
    "soil": 70,
    "rain": 10,
    "ph": 7.0,
    "status": "WASPADA",
}

client.publish(TOPIC, json.dumps(payload))
client.disconnect()
```

Setelah publisher dijalankan, periksa hasilnya:

```bash
curl "http://localhost:5000/api/flood/latest?location=ketintang"
```

Checklist pengujian:

- Backend berhasil terhubung ke broker.
- Log menampilkan topic yang disubscribe.
- Payload JSON berhasil diproses.
- Data terbaru muncul pada endpoint API.
- Record baru tersimpan pada tabel `flood_data`.
- Dashboard menampilkan perubahan status atau nilai sensor.

---

## 18. Troubleshooting

### Backend berjalan tetapi tidak ada data terbaru

Periksa:

1. Broker dan port MQTT benar.
2. Username dan password MQTT tersedia pada `.env`.
3. Topic ESP32 sama dengan `MQTT_TOPIC_FLOOD_LW` atau `MQTT_TOPIC_FLOOD_KT`.
4. Payload yang dikirim merupakan JSON valid.
5. Backend menampilkan log koneksi MQTT berhasil.

### Data API kosong

Periksa koneksi MariaDB dan isi tabel:

```sql
SELECT *
FROM flood_data
ORDER BY id DESC
LIMIT 10;
```

Jika database belum berisi data, endpoint dapat menggunakan cache memory selama subscriber telah menerima pesan MQTT.

### Status tidak sesuai

Pastikan:

- `jarak` menggunakan satuan centimeter.
- Nilai `jarak` tidak tertukar dengan ketinggian absolut.
- Payload tidak mengirimkan status lama yang menimpa hasil perhitungan backend.
- Threshold backend dan frontend tetap sama.

### Frontend tidak dapat mengakses API

Periksa:

- Backend aktif pada port yang benar.
- Konfigurasi base URL frontend.
- Proxy atau rewrite Next.js jika frontend dan backend menggunakan origin berbeda.
- Browser DevTools pada tab Network untuk melihat status response.

### MQTT gagal terhubung

Jika menggunakan port `8883`, pastikan TLS aktif dan koneksi keluar tidak diblokir firewall. Backend tetap dapat menyala ketika broker gagal, tetapi data real-time tidak akan diperbarui.

---

## 19. Keamanan

- Jangan menyimpan password database, password MQTT, token penelitian, atau secret lain di repository.
- Simpan credential hanya pada file `.env` lokal/server.
- Jangan menaruh credential rahasia di frontend karena kode frontend dapat dilihat melalui browser.
- Gunakan `.env.example` hanya sebagai template nama variabel.
- Gunakan placeholder ketika menulis contoh kode atau command.
- API penelitian `/api/v1/flood/readings` membutuhkan `Authorization: Bearer` dan harus dikonfigurasi melalui backend.
- API publik hanya boleh mengekspos field yang memang aman untuk publik.

Contoh konfigurasi tanpa secret:

```dotenv
DB_HOST=localhost
DB_PORT=3306
DB_NAME=ussc_db
DB_USER=your_database_user
DB_PASSWORD=your_database_password

MQTT_BROKER=your-mqtt-broker.example.com
MQTT_TCP_PORT=8883
MQTT_FLOOD_USERNAME=your_mqtt_username
MQTT_FLOOD_PASSWORD=your_mqtt_password

MQTT_TOPIC_FLOOD_LW=unesa/flows/lidahwetan
MQTT_TOPIC_FLOOD_KT=unesa/flows/ketintang
```

---

## 20. Dokumentasi Lanjutan

Gunakan dokumen berikut untuk informasi yang lebih spesifik:

- [Indeks dokumentasi developer](./README.md)
- [Dokumentasi detail source code](./docs/flood/README.md)
- [Dokumentasi teknis modul banjir](../flood.md)
- [Referensi API project](../API.md)
- [Arsitektur sistem](./01-arsitektur.md)
- [Setup lokal](./02-setup-lokal.md)
- [MQTT dan pemrosesan data](./03-mqtt-dan-data.md)
- [API dan kontrak data](./04-api.md)
- [Frontend](./05-frontend.md)
- [Operasional dan troubleshooting](./06-operasional.md)

Dokumen ini adalah titik awal yang disarankan untuk developer baru. Setelah memahami gambaran umum, lanjutkan ke dokumentasi detail source code untuk mempelajari implementasi setiap file.


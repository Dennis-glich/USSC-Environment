# Frontend program monitoring banjir

Dokumen ini menjelaskan bagaimana halaman monitoring banjir dirangkai, dari pemilihan lokasi sampai kartu sensor, grafik, tabel riwayat, dan unduhan. File halaman utama adalah [`frontend/app/lingkungan/page.tsx`](../../frontend/app/lingkungan/page.tsx); komponen laporan bulanan berada di [`frontend/app/components/flood/FloodDownloadModal.tsx`](../../frontend/app/components/flood/FloodDownloadModal.tsx). Potongan kode di bawah mengikuti implementasi saat dokumentasi ini ditulis; gunakan nama fungsi sebagai acuan jika source berubah.

## 1. Hubungan frontend dengan alur data

```text
ESP32 -> MQTT -> backend/kirimesp/ambildata.py -> flood_data
                                          -> cache MQTT / SSE
frontend/app/lingkungan/page.tsx <- API flood + Node Manager
```

Dashboard menggunakan API backend untuk endpoint banjir legacy (`lidah`/`ketintang`) dan Node Manager untuk lokasi/node dinamis. Data live, chart, dan tabel riwayat mengambil jalur request masing-masing. Token API penelitian tidak pernah dibutuhkan atau boleh ditaruh di browser.

## 2. Halaman dan dependency

```tsx
"use client";

import MainLayout from "../components/layout/MainLayout";
import { ApiService } from "../../lib/api";
import { NodeManagerApi } from "../../lib/node-manager";
import FloodDownloadModal from "../components/flood/FloodDownloadModal";
```

`use client` diperlukan karena halaman memakai React state/effect, DOM, dan Chart.js. `MainLayout` menyediakan kerangka aplikasi. `ApiService` memanggil API backend banjir/cuaca, `NodeManagerApi` membaca konfigurasi serta histori node, sedangkan modal laporan dipasang sebagai komponen terpisah.

Halaman mendaftarkan komponen Chart.js yang dipakai sebelum membuat grafik:

```tsx
Chart.register(
  CategoryScale, LinearScale, PointElement, LineElement,
  LineController, Filler, Tooltip, Legend, Title
);
```

## 3. Lokasi aktif dan kompatibilitas API lama

```tsx
const DEFAULT_LOCATIONS = [
  { key: "flood-lidahwetan", legacyKey: "lidah", name: "Lidah Wetan", location: "Kampus Lidah Wetan UNESA" },
  { key: "flood-ketintang", legacyKey: "ketintang", name: "Ketintang", location: "Kampus Ketintang UNESA" },
];

const activeLocation = locations.find((l) => l.key === selectedLocationKey) || locations[0];
const location = activeLocation.legacyKey || "lidah";
```

`key` mengidentifikasi node pada Node Manager; `legacyKey` adalah key yang diterima API flood lama. Perbedaan ini penting: lokasi tambahan dapat memiliki `key` sendiri tanpa diasumsikan sebagai `lidah` atau `ketintang`.

Pada awal halaman, konfigurasi Node Manager disaring agar hanya titik banjir/lingkungan/cuaca yang tampil. Lokasi default tetap dimasukkan ke map, kemudian node konfigurasi ditambahkan atau diperbarui:

```tsx
const floodNodes = cfg.nodes.filter((n) => {
  const cat = (n.category || "").toLowerCase();
  const key = (n.node_key || "").toLowerCase();
  return cat === "flood" || cat === "environment" || cat === "weather" || key.startsWith("flood-");
});
```

Halaman menerima query `?loc=` atau `?location=` untuk memilih titik awal. Saat pengguna memilih lokasi, state dan URL diperbarui; klik di luar dropdown menutup menu. Jika sesi server mengembalikan `role === "admin"`, halaman menampilkan tautan untuk mengelola node. Pemeriksaan UI ini mengatur visibilitas tautan, bukan pengganti otorisasi backend.

## 4. State yang menggerakkan tampilan

State utama halaman mencakup lokasi, pembacaan terbaru, riwayat, titik chart, cuaca, batas jumlah baris, serta status modal:

```tsx
const [data, setData] = useState<FloodSensorData | null>(null);
const [history, setHistory] = useState<HistoryEntry[]>([]);
const [chartPoints, setChartPoints] = useState<ChartPoint[]>([]);
const [rowsLimit, setRowsLimit] = useState<number | "all">(25);
const [cityWeather, setCityWeather] = useState<{ temperature?: number; humidity?: number }>({});
const [isDownloadModalOpen, setIsDownloadModalOpen] = useState(false);
```

`data` dipakai untuk kartu sensor dan status terkini. `history` dipakai untuk tabel dan fallback grafik. `chartPoints` menyimpan hasil khusus grafik. Ketika lokasi berganti, data lokasi sebelumnya dikosongkan sebelum request baru agar pembacaan lama tidak terlihat sebagai milik lokasi baru.

## 5. Normalisasi status dan tampilan nilai sensor

```tsx
const determineFloodStatus = (water?: number | null, explicitStatus?: string) => {
  if (explicitStatus) {
    const s = String(explicitStatus).trim().toUpperCase();
    if (s === "DARURAT" || s === "BAHAYA") return "DARURAT";
    if (s === "WASPADA") return "WASPADA";
    if (s === "NORMAL" || s === "AMAN") return "NORMAL";
  }
  if (water === null || water === undefined || isNaN(water)) return "--";
  if (water <= 125) return "DARURAT";
  if (water <= 145) return "WASPADA";
  return "NORMAL";
};
```

Status eksplisit dari perangkat/backend diprioritaskan. Jika tidak ada, frontend menggunakan fallback berdasarkan nilai `jarak` (cm): sampai 125 darurat, lebih dari 125 sampai 145 waspada, di atas 145 normal. `BAHAYA`/`AMAN` disetarakan dengan istilah UI `DARURAT`/`NORMAL`. Nilai tidak tersedia ditampilkan sebagai `--`, bukan dibuat seolah-olah pengukuran nyata.

`getStatusClass()` menerjemahkan status menjadi class CSS (`danger`, `warning`, `safe`, atau `offline`). Helper `formatSensor()` mengubah angka menjadi teks dengan unit, memberi satu angka desimal untuk suhu, dan menangani `null`/nilai nonnumerik.

> Jika ambang status berubah, selaraskan logika perangkat, subscriber/backend, `FloodLocationView` bila masih dipakai, halaman ini, dokumentasi, dan test. Batas 125 dan 145 harus diuji secara eksplisit.

## 6. Mengambil data terbaru, grafik, dan tabel

### Data grafik: `fetchRecentChartData()`

Untuk lokasi yang memiliki legacy key, frontend meminta data 24 jam dengan bucket 1 menit:

```tsx
const query = new URLSearchParams({
  location: activeLocation.legacyKey,
  limit: "30",
  hours: "24",
  interval: "1m",
});
const response = await fetch(`/api/flood/recent?${query.toString()}`, { cache: "no-store" });
```

Response dipetakan ke `ChartPoint`: alias `water`/`water_level`, `temp`/`suhu_udara`/`air_temp`, dan `soil`/`soil_moisture` dinormalisasi menjadi satu bentuk internal. Jika endpoint legacy tidak memberi data, fungsi mencoba `NodeManagerApi.getNodeHistory()`. Jika kedua jalur kosong, titik grafik dikosongkan.

### Riwayat tabel: `fetchHistoryData()`

Lokasi legacy meminta `ApiService.getFloodHistory(location, limit, "10m")`. Data ditransformasikan ke field yang dipakai tabel: tanggal/waktu, air, suhu udara, suhu air, kelembapan tanah, pH, dan status. Bila respons kosong, frontend mencoba histori hari ini, kemudian histori Node Manager. Opsi tampilan membatasi baris; nilai `all` saat ini dibatasi menjadi 50 record pada request.

### Polling data live

`pollLatestSensorData()` memeriksa pembacaan terbaru Node Manager, mencocokkan `node_key`, lalu memetakan metrik sensor menjadi objek `FloodSensorData`. Untuk lokasi legacy, `ApiService.getFloodLatest()` melengkapi status, sensor yang hanya ada pada response database, dan `id` terbaru. Perubahan `id` memicu refresh chart dan riwayat.

Saat ini pemeriksaan live dipanggil setiap 1,5 detik; chart disegarkan lagi setiap 10 detik. Efek interval selalu mengembalikan `clearInterval` saat dependency berubah atau halaman dilepas. Tombol refresh manual menjalankan polling, fetch chart, dan fetch tabel bersama-sama.

### Cuaca eksternal

`ApiService.getSurabayaWeather()` mengisi suhu dan kelembapan kota sekali saat halaman dimuat. Jika request gagal, UI menggunakan nilai fallback `31.0 °C` dan `68%`; angka tersebut adalah fallback antarmuka, bukan pembacaan sensor lokasi.

## 7. Grafik dan kartu sensor

Halaman membuat tiga grafik garis Chart.js: jarak/ketinggian air, suhu udara, dan kelembapan tanah. Urutan sumber datanya:

1. `chartPoints` dari endpoint recent.
2. Maksimal 10 baris terbaru dari riwayat, dibalik agar kronologis.
3. Satu titik dari data live bila histori belum tersedia.
4. Label menunggu database dengan nilai nol sebagai placeholder visual.

Saat memperbarui chart, instance lama dihancurkan sebelum instance baru dibuat. Cleanup juga memanggil `destroy()` ketika komponen dilepas. Grafik memakai tooltip timestamp jika tersedia, skala dan unit sesuai sensor, serta jumlah titik yang menentukan ukuran marker.

Kartu monitoring menampilkan `jarak`, suhu udara, suhu air, pH, kelembapan tanah, intensitas hujan, cuaca Surabaya, dan status. Alias suhu (`suhu_udara`/`suhu_air_1`, `suhu_air`/`suhu_air_2`) menjaga kompatibilitas payload perangkat berbeda. Nilai pH diberi deskripsi/kode warna berdasarkan rentang pH; `status_ph` digunakan sebagai fallback label bila nilai angka tidak tersedia. Panel ESP32 menampilkan suhu dan kelembapan panel dari `temp_panel` dan `hum_panel`.

## 8. Tabel dan ekspor CSV lokal

Tabel menampilkan riwayat terbaru lebih dahulu. Tombol refresh menjalankan `handleManualRefresh`; tombol **Ekspor CSV** memanggil `downloadHistoryCSV`. Ekspor lokal menggunakan data `sortedHistory` yang sudah dimuat ke browser, bukan meminta semua riwayat database. Fungsi menambahkan BOM UTF-8 agar Excel mengenali karakter, membuat Blob, lalu mengklik tautan unduhan sementara.

```tsx
<button onClick={downloadHistoryCSV} title="Ekspor CSV">
  <i className="bi bi-download" />
  <span>Ekspor CSV</span>
</button>
```

Kolom ekspor meliputi timestamp, jarak, suhu udara/air, kelembapan tanah, pH, dan status. Kosong/nonangka ditulis `--`; alias status dinormalisasi. Perlu dibedakan dari laporan bulanan: CSV lokal hanya memuat baris histori yang sudah tersedia di halaman.

## 9. Pemasangan modal unduh laporan bulanan

State buka/tutup dan tombol pemanggil berada di halaman `lingkungan`:

```tsx
const [isDownloadModalOpen, setIsDownloadModalOpen] = useState(false);

<button onClick={() => setIsDownloadModalOpen(true)} title="Unduh Laporan Bulanan">
  <i className="bi bi-file-earmark-spreadsheet" />
</button>
```

Modal dipasang sebagai child halaman dan menerima identitas lokasi yang sedang aktif:

```tsx
{/* MODAL UNDUH LAPORAN */}
<FloodDownloadModal
  isOpen={isDownloadModalOpen}
  onClose={() => setIsDownloadModalOpen(false)}
  locationKey={location}
  locationName={activeLocation.name}
/>
```

- `isOpen` menentukan apakah modal dirender.
- `onClose` menutup modal dan mengembalikan state parent ke `false`.
- `locationKey` meneruskan key legacy (`lidah`/`ketintang`) untuk export backend.
- `locationName` digunakan sebagai label lokasi di modal.

Di dalam `FloodDownloadModal.tsx`, pengguna memilih bulan dan tahun. Untuk lokasi legacy, komponen memanggil `ApiService.getFloodExportUrl(locationKey, "monthly", year, month)` lalu melakukan navigasi browser ke URL unduhan. Jika `nodeKey` diberikan, komponen membangun rentang tanggal penuh dan meminta CSV melalui `NodeManagerApi.getExportUrl()`. Modal pada halaman ini tidak mengirim `nodeKey`, sehingga jalur yang dipakai adalah export flood bulanan backend. Backend mengelompokkan pembacaan per 10 menit dan mengembalikan CSV dengan BOM UTF-8.

## 10. Ringkasan endpoint yang dipakai halaman

| Kebutuhan UI | Sumber | Endpoint/metode |
|---|---|---|
| Pembacaan cepat Node Manager | Node Manager | `NodeManagerApi.getLatest()` |
| Pembacaan terbaru lokasi legacy | Flood API | `GET /api/flood/latest?location=...` |
| Data grafik | Flood API | `GET /api/flood/recent?location=...&hours=24&interval=1m` |
| Histori tabel | Flood API | `ApiService.getFloodHistory(..., "10m")` |
| Fallback histori dinamis | Node Manager | `NodeManagerApi.getNodeHistory()` |
| Cuaca kota | API cuaca | `ApiService.getSurabayaWeather()` |
| Laporan bulanan | Export flood | `GET /api/flood/export?...period=monthly...` melalui URL helper |

Endpoint lengkap dan perilaku query dijelaskan di [API flood utama](04-api-flood.md), [API public dan research](05-api-public-research.md), serta [database](06-database.md).

## 11. Checklist ketika mengubah frontend

- Tangani `null`, response kosong, kegagalan HTTP, timestamp yang hilang, dan alias field lama.
- Jangan menampilkan fallback cuaca/placeholder sebagai data sensor aktual.
- Pertahankan pemisahan key node dinamis dengan legacy key API.
- Jika mengubah polling, selalu bersihkan interval saat effect cleanup.
- Jika mengubah chart, hancurkan instance Chart.js lama.
- Jangan pernah menaruh token research atau credential backend di browser.
- Jalankan `npm run lint` dan `npm run build` dari `frontend/`.
- Jalankan test backend banjir jika perubahan menyentuh kontrak API/data.
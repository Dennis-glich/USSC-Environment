# Testing, PM2, dan troubleshooting

## Test otomatis

```bash
source ussc_venv/bin/activate
python -m unittest discover -s backend/tests -p 'test_flood*.py' -v
```

Test research memeriksa token, API disabled, filter, limit, dan tidak adanya raw payload secara default. Test public memeriksa field aman dan lokasi invalid.

## Test manual research

```bash
set -a; source .env; set +a
curl -i -H "Authorization: Bearer $FLOOD_RESEARCH_API_KEY" \
  'http://127.0.0.1:5000/api/v1/flood/readings?location=lidah&limit=10'
```

`401` berarti token/header salah. `503 API penelitian belum dikonfigurasi` berarti process tidak membaca key. `503 Data penelitian belum dapat diakses` berarti cek traceback PM2. `200` berarti query berhasil; data boleh kosong.

## PM2

```bash
pm2 list
pm2 describe ussc-backend
pm2 logs ussc-backend --lines 100
pm2 restart ussc-backend --update-env
pm2 save
```

Jangan menjalankan `python backend/app.py` manual di port 5000 ketika PM2 sudah listen. Periksa process dengan:

```bash
sudo ss -ltnp | grep ':5000'
```

## Diagnosis 503

1. Request tanpa token harus `401`.
2. Pastikan `Config` dapat terhubung ke database.
3. Pastikan tabel/kolom `flood_data` ada.
4. Baca `pm2 logs`, bukan hanya response generik.
5. Jika muncul `Not enough parameters for the SQL statement`, perbaiki `DATE_FORMAT` sesuai dokumen API research.
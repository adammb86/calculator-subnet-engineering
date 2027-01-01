# calculator-subnet-engineering

Kalkulator web untuk membagi jaringan IPv4 menjadi subnet (termasuk VLSM), dibuat dengan FastAPI dan dilengkapi pengujian otomatis serta Docker.

## Yang bisa dicoba

- **Subnet**: masukkan alamat IP dan prefix untuk mendapatkan network, broadcast, rentang host, dan jumlah host.
- **VLSM**: masukkan satu blok jaringan dan kebutuhan host tiap bagian untuk mendapatkan pembagian subnetnya.

## Kebutuhan

- [uv](https://docs.astral.sh/uv/), yang juga menyiapkan Python 3.12
- Docker, hanya kalau ingin menjalankannya dalam container

## Cara menjalankan

```bash
git clone https://github.com/adammb86/calculator-subnet-engineering.git
cd calculator-subnet-engineering
uv sync --dev
uv run fastapi dev main.py
```

Buka `http://127.0.0.1:8000`. Dokumentasi API tersedia di `http://127.0.0.1:8000/docs`.

## Mencoba API

```bash
curl "http://127.0.0.1:8000/api/subnet?ip=172.16.5.130&prefix=25"

curl -X POST http://127.0.0.1:8000/api/vlsm \
  -H "Content-Type: application/json" \
  -d '{"network": "192.168.1.0/24", "kebutuhan_host": [100, 50, 20, 2]}'
```

## Menjalankan pengujian

```bash
uv run pytest test_main.py -v --cov=main --cov-report=term-missing
```

Pengujian yang sama berjalan otomatis di GitHub Actions, diikuti pembuatan image Docker dan smoke test.

## Docker

```bash
docker build -t subnet-calculator .
docker run -d --name subnet-app -p 8000:8000 subnet-calculator
```

Periksa container yang sedang berjalan dengan smoke test:

```bash
uv run python scripts/smoke_test.py http://127.0.0.1:8000
```

Hentikan dan hapus container dengan `docker rm -f subnet-app`.

## Isi proyek

- `main.py`: perhitungan subnet, VLSM, dan API
- `index.html`: tampilan web
- `test_main.py`: pengujian otomatis
- `scripts/smoke_test.py`: pemeriksaan singkat pada aplikasi yang sedang berjalan
- `SPEC.md`, `DESIGN.md`, `issues/`: spesifikasi, rancangan tampilan, dan daftar tugas

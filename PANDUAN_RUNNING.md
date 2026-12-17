# Panduan Running -- Module 1 (Digital Representation, Colour & Memory)

Panduan ini menjelaskan cara menjalankan seluruh proyek dari awal (generate data,
self-test, sampai membuka laporan HTML). Semua perintah dijalankan **dari root
folder proyek** (folder yang sama dengan file ini).

---

## 1. Prasyarat

| Kebutuhan | Versi minimal | Wajib? |
|---|---|---|
| Python | 3.x (teruji di 3.11 / 3.12) | Ya |
| `numpy` | >= 1.24 | Ya |
| `pillow` | >= 10.0 | Opsional (hanya `format_compare.py` & cross-check `luma.py`) |
| `make` | GNU make | Opsional (bisa pakai perintah `python3` langsung) |
| Node.js / `npx` | terbaru | Opsional (hanya untuk server web lokal) |

Cek Python Anda:

```bash
python3 --version
```

## 2. Setup Awal (sekali saja)

```bash
# masuk ke folder proyek
cd "Module 1"

# (disarankan) buat virtual environment
python3 -m venv .venv
source .venv/bin/activate          # macOS / Linux
# .venv\Scripts\activate           # Windows PowerShell

# install dependensi
python3 -m pip install -r requirements.txt
```

## 3. Alur Cepat (4 langkah)

```bash
make PY=python3 data      # 1) generate data sintetis -> data/
make PY=python3 test      # 2) jalankan semua self-test -> "ALL CHECKS PASSED"
make PY=python3 report    # 3) build laporan -> report/report.html
open report/report.html   # 4) buka laporan (macOS)
```

> Jika `make` tidak tersedia (mis. Windows tanpa Git Bash/WSL), lihat
> [bagian 4](#4-tanpa-make-jalankan-manual).

## 4. Tanpa `make` (jalankan manual)

Urutan perintah yang sama persis dengan isi `Makefile`:

```bash
# 1) buat data sintetis (21 gambar + manifest.csv)
python3 make_data.py --out data

# 2) jalankan semua self-test
python3 tests.py
# Output yang diharapkan: "ALL CHECKS PASSED" (10/10)

# 3) build artefak laporan
python3 gamma_resize_bug.py --fix --out report/
python3 resample.py --image data/relief.ppm --factor 2 --methods naive-box,linear-box --out report/
python3 format_compare.py --image data/crop_hifreq.ppm --out report/
python3 format_compare.py --image data/crop_smooth.ppm --out report/
python3 report.py
```

### End-to-end dalam satu baris

```bash
python3 make_data.py --out data && python3 tests.py && \
python3 gamma_resize_bug.py --fix --out report/ && \
python3 resample.py --image data/relief.ppm --factor 2 --methods naive-box,linear-box --out report/ && \
python3 format_compare.py --image data/crop_hifreq.ppm --out report/ && \
python3 format_compare.py --image data/crop_smooth.ppm --out report/ && \
python3 report.py
```

## 5. Target `Makefile`

| Target | Fungsi |
|---|---|
| `make PY=python3 data` | Generate data sintetis deterministik ke `data/` |
| `make PY=python3 test` | Jalankan seluruh self-test (`tests.py`) |
| `make PY=python3 report` | Generate semua artefak + `report/report.html` (otomatis `data` dulu) |
| `make PY=python3 all` | `data` + `test` + `report` |
| `make PY=python3 clean` | Hapus `data/`, `report/`, file temp, `__pycache__/` |

> `PY ?= python` adalah default di Makefile. Di macOS/Linux biasanya binary-nya
> `python3`, jadi selalu tambahkan `PY=python3` (atau buat alias). Di Windows
> dengan Git Bash, `make PY=python` biasanya sudah benar.

## 6. Menjalankan Modul Satu per Satu

Semua modul bisa dijalankan mandiri dari root proyek:

| Modul | Contoh perintah | Guna |
|---|---|---|
| `make_data.py` | `python3 make_data.py --out data` | Generate 21 gambar sintetis + `manifest.csv` |
| `tests.py` | `python3 tests.py` | Semua self-test + pencocokan referensi |
| `histogram.py` | `python3 histogram.py --image data/gradient.ppm --channel luma --bins 16` | Histogram dari kode mentah |
| `luma.py` | `python3 luma.py --selftest` / `python3 luma.py --cross-check` | RGB -> grayscale (decode, Rec.709, encode) |
| `cvd.py` | `python3 cvd.py --selftest --legend` | Simulasi buta warna (deuteranopia/protanopia) |
| `resample.py` | `python3 resample.py --image data/relief.ppm --factor 2 --methods naive-box,linear-box --out report` | Nearest / bilinear / gamma-correct box |
| `gamma_resize_bug.py` | `python3 gamma_resize_bug.py --diagnose` atau `--fix --out report/` | Diagnosis bug downscale gamma |
| `format_compare.py` | `python3 format_compare.py --image data/crop_hifreq.ppm --out report` | Bandingkan ukuran & PSNR JPG/PNG/WebP/AVIF |
| `budget.py` | `python3 budget.py --wh 1920 1080 --bpp 24 --fps 60 --seconds 10` | Hitung byte/frame, bandwidth, ms/frame |
| `report.py` | `python3 report.py` | Tulis `report/budget.md` + `report/report.html` |

Catatan:
- `budget.py` tanpa argumen juga jalan (memakai contoh bawaan / `--set`).
- `format_compare.py` tanpa `--image` otomatis memakai `data/crop_hifreq.ppm`.
- Modul yang butuh `data/` (`resample.py`, `format_compare.py`, `report.py`, dll.)
  baru bisa dijalankan setelah `make_data.py` / `make data`.

## 7. Melihat Hasil / Laporan

File yang dihasilkan setelah langkah 3:

```
report/
├── report.html               <- laporan utama (gambar di-inline)
├── budget.md
├── formats_crop_hifreq.md
├── formats_crop_smooth.md
├── visual_report_naive.png
├── visual_report_linear.png
├── relief.png, relief_naive.png, relief_linear.png, relief_diff.png, ...
└── *.ppm
```

Cara membuka:

```bash
# Langsung dari file
open report/report.html                      # macOS
xdg-open report/report.html                  # Linux
start report\report.html                     # Windows

# Sebagai website lokal (root index.html redirect ke report/report.html)
python3 -m http.server 8000
# lalu buka http://localhost:8000/

# atau dengan Node.js
npx serve .
# lalu buka http://localhost:3000/
```

## 8. Bersih-bersih

```bash
make PY=python3 clean
# atau manual:
rm -rf data report _tmp_selftest.* __pycache__
```

Setelah `clean`, jalankan ulang dari langkah 3.

## 9. Troubleshooting

| Gejala | Penyebab & solusi |
|---|---|
| `make: command not found` | `make` belum terpasang. Jalankan perintah manual di [bagian 4](#4-tanpa-make-jalankan-manual), atau di Windows pakai Git Bash / WSL. |
| `python: command not found` (saat `make`) | Binary-nya `python3`. Jalankan `make PY=python3 ...`. |
| `ModuleNotFoundError: No module named 'numpy'` | Belum install dependensi, atau venv belum aktif. Jalankan `python3 -m pip install -r requirements.txt`. |
| `format_compare.py` error soal Pillow | `pillow` belum terpasang: `python3 -m pip install "pillow>=10.0"`. |
| `FileNotFoundError: data/...` | Data belum dibuat. Jalankan `python3 make_data.py --out data` (atau `make PY=python3 data`). |
| `tests.py` gagal | Pastikan berada di root proyek dan dependensi sudah terpasang; cek output baris `FAIL`. |
| Port 8000/3000 sudah dipakai | Ganti port: `python3 -m http.server 8080` atau `npx serve -l 3001 .`. |

## 10. Ringkasan Cepat

```bash
python3 -m pip install -r requirements.txt
make PY=python3 data && make PY=python3 test && make PY=python3 report
open report/report.html
```

# Backend - Peacock Egg Fertility Classification

Backend untuk training dan konversi model CNN untuk identifikasi fertilitas telur merak.

> **PENTING:** Repository ini hanya berisi **source code**. Dataset gambar dan file model hasil training **TIDAK disertakan** karena ukurannya terlalu besar untuk GitHub. Lihat section [Dataset](#dataset) dan [Model](#model-trained) di bawah untuk cara mendapatkan/membuatnya.

---

## Prerequisites

- Python 3.9+ (recommended 3.10–3.12)
- pip
- (Opsional) NVIDIA GPU + CUDA untuk training lebih cepat
- Git

## Quick Start

```bash
# 1. Clone repo
git clone https://github.com/USERNAME/peacock-egg-cnn-backend.git
cd peacock-egg-cnn-backend

# 2. Buat virtual environment
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Siapkan dataset (lihat section Dataset di bawah)
# 5. Training model (lihat section Training)
```

---

## Struktur Folder

```
backend/
├── dataset/           # Dataset gambar telur merak (TIDAK disertakan, lihat section Dataset)
│   ├── fertil/        # 677 gambar telur fertil
│   ├── infertil/      # 240 gambar telur infertil
│   └── raw/           # Gambar original
├── models/            # File model hasil training (TIDAK disertakan)
│   ├── best_model.h5
│   └── peacock_egg_classifier.tflite
├── notebooks/         # Script eksplorasi
├── src/               # Source code utama
│   ├── model.py                 # Arsitektur CNN
│   ├── data_loader.py           # Loading & preprocessing data
│   ├── train.py                 # Training script
│   ├── evaluate.py              # Evaluasi model
│   ├── convert_to_tflite.py     # Konversi ke TFLite
│   ├── convert_to_tfjs.py       # Konversi ke TFJS
│   ├── generate_fingerprints.py # Generate fingerprint dataset
│   └── utils.py                 # Utility functions
├── main.py            # FastAPI app untuk inferensi
├── output/            # Output training (plot, metrics) — TIDAK disertakan
├── requirements.txt   # Dependencies Python
└── README.md
```

---

## Dataset

> Folder `dataset/` **TIDAK disertakan** dalam repo ini (ukuran 2.1 GB).

### Cara Mendapatkan Dataset

Hubungi author repo untuk mendapatkan akses ke dataset, atau kumpulkan sendiri dengan struktur berikut:

```
dataset/
├── fertil/        # Gambar telur merak fertile
│   ├── 20251024_190127.jpg
│   └── ...
└── infertil/      # Gambar telur merak infertile
    ├── 20251024_190811.jpg
    └── ...
```

### Statistik Dataset (referensi)

| Kelas | Jumlah | Persentase |
|-------|--------|------------|
| Fertil | 677 gambar | 73.8% |
| Infertil | 240 gambar | 26.2% |
| **Total** | **917 gambar** | 100% |

Rasio kelas 2.8:1 (imbalanced) — ditangani dengan class weights & data augmentation saat training.

---

## Model Trained

> File model `.h5` dan `.tflite` **TIDAK disertakan** dalam repo ini.

Setelah training selesai, model akan disimpan di:
- `models/best_model.h5` — model Keras (~35 MB)
- `models/peacock_egg_classifier.tflite` — model TFLite untuk deployment (~42 MB)

**Cara mendapatkan model:**
1. Training sendiri dengan dataset di atas (lihat section Training), atau
2. Hubungi author repo untuk request file model trained.

---

## Training Model

```bash
cd src
python train.py --data_dir ../dataset --epochs 100 --batch_size 32
```

### Options

- `--data_dir`: Path ke dataset (default: `dataset`)
- `--epochs`: Jumlah epochs (default: 100)
- `--batch_size`: Batch size (default: 32)
- `--img_size`: Ukuran gambar input (default: `224 224`)
- `--learning_rate`: Learning rate (default: 0.0001)
- `--pretrained`: Gunakan EfficientNetB0 pretrained (flag)
- `--class_weights`: Metode class weight (`balanced` | `aggressive` | `inverse`, default: `aggressive`)

---

## Evaluasi Model

```bash
cd src
python evaluate.py --model_path ../models/best_model.h5 --test_dir ../dataset
```

## Konversi ke TFLite

```bash
cd src
python convert_to_tflite.py \
  --model_path ../models/best_model.h5 \
  --output_tflite ../models/peacock_egg_classifier.tflite \
  --quantization float16
```

## Konversi ke TensorFlow.js (opsional)

```bash
cd src
python convert_to_tfjs.py \
  --model_path ../models/best_model.h5 \
  --output_dir ../tfjs_model
```

---

## Menjalankan API Server (FastAPI)

```bash
# Pastikan model peacock_egg_classifier.tflite sudah ada di folder models/
uvicorn main:app --reload --port 8000
```

Endpoint:
- `POST /api/predict` — inferensi fertilitas telur
- `GET /health` — health check

---

## Notebooks

Script eksplorasi tersedia di folder `notebooks/`:

- `01_exploration.py` — Eksplorasi data awal

Jalankan dengan:

```bash
python notebooks/01_exploration.py
```

---

## Tech Stack

- **TensorFlow / Keras** — Deep learning framework
- **FastAPI** — API server untuk inferensi
- **OpenCV** — Image processing
- **NumPy / Pillow** — Array & image manipulation
- **scikit-learn** — Evaluation metrics
- **Matplotlib** — Visualisasi training history

---

## License

Hubungi author untuk informasi lisensi.

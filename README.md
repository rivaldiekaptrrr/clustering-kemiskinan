<h1 align="center">Indonesia Poverty Clustering (K-Means)</h1>

<p align="center">
  <strong>Multidimensional poverty clustering and socio-economic profiling across 476 Indonesian regencies and cities.</strong><br>
  <em>Built with Python, scikit-learn K-Means Clustering, Seaborn Visualization, and AI-Assisted Executive Reporting</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python 3.x" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter Notebook" />
  <img src="https://img.shields.io/badge/scikit--learn-K--Means-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/pandas-Data%20Analysis-150458?logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/OpenAI%20SDK-AI%20Reporting-412991?logo=openai&logoColor=white" alt="OpenAI SDK" />
</p>

<p align="center">
  🌐 <strong>Select Language / Pilih Bahasa:</strong><br>
  <b><a href="#-english-documentation">English</a></b> &nbsp;|&nbsp; <b><a href="#-dokumentasi-bahasa-indonesia">Bahasa Indonesia</a></b>
</p>

---

<a name="-english-documentation"></a>
# 🇬🇧 English Documentation

> **Indonesia Poverty Clustering** is an end-to-end data science notebook for analysts, researchers, and policymakers to uncover multidimensional poverty patterns across Indonesian regencies/cities (*Kabupaten/Kota*) beyond single-metric poverty rates (`P0`).

### Table of Contents
- [Key Features](#key-features)
- [Clustering Results & Visualization](#clustering-results--visualization)
- [Prerequisites](#prerequisites)
- [Installation & Usage](#installation--usage)
- [Configuration](#configuration)
- [Pipeline Overview](#pipeline-overview)
- [Project Structure](#project-structure)
- [Privacy & Security](#privacy--security)

<a name="key-features"></a>
## ✨ Key Features

- 🧹 **Automated Data Cleaning & Outlier Handling** — Parses Indonesian comma-decimal numeric strings, removes empty rows, and filters extreme outliers using a Z-Score threshold (`|z| < 3`), refining 514 raw regions down to 476 clean *Kabupaten/Kota* records.
- ⚙️ **Feature Engineering & Standardization** — Derives `Rasio_Pengangguran_AngkatanKerja` and `Kategori_IPM`, then standardizes 10 socio-economic indicators with `StandardScaler` (`mean = 0`, `std = 1`).
- 🎯 **K-Means Clustering (`K = 2`)** — Groups regions into **Cluster 0 (Developed / Low Poverty)** and **Cluster 1 (Lagging / High Poverty)**, validated against official `Klasifikasi Kemiskinan` labels and evaluated with Silhouette Score (`0.3015`).
- 📊 **Publication-Ready Visualization** — Plots Adjusted Per Capita Expenditure against the Human Development Index (HDI/IPM) colored by cluster assignment.
- 🤖 **AI-Assisted Executive Reporting** — Sends summary statistics, Pearson correlation matrices, crosstab validation, and cluster profiles to an OpenAI-compatible LLM endpoint to generate a structured policy report ([result/report.md](./result/report.md)).

<a name="clustering-results--visualization"></a>
## 📈 Clustering Results & Visualization

![K-Means Poverty Clustering Result](./result/clustering.png)

| Metric / Indicator | Cluster 0 (Developed) | Cluster 1 (Lagging) |
| :--- | :---: | :---: |
| **Region Count** | 147 Kabupaten/Kota | 329 Kabupaten/Kota |
| **Mean Poverty Rate (`P0`)** | 8.59% | 12.83% |
| **Human Development Index (IPM)** | 75.70 | 68.07 |
| **Adjusted Expenditure / Capita** | Rp 12.50M / year | Rp 9.40M / year |
| **Mean Years of Schooling** | 9.72 years | 8.03 years |
| **Proper Sanitation Access** | 88.55% | 75.49% |
| **Constant-Price GRDP (PDRB)** | Rp 32.08M | Rp 10.29M |

- **Silhouette Score:** `0.3015` (fair separation, reflecting the continuous spectrum of regional poverty).
- **Strongest Negative Correlations with Poverty (`P0`):** Adjusted Expenditure per Capita (`r = -0.574`), IPM (`r = -0.546`), and Life Expectancy (`r = -0.446`).

<a name="prerequisites"></a>
## 📋 Prerequisites

- **Python** 3.x (tested in Google Colab Python 3 environment)
- **Jupyter Notebook / JupyterLab** or **Google Colab**
- **Dataset file:** `Klasifikasi Tingkat Kemiskinan di Indonesia.csv` (semicolon-delimited `;`, not included in this repository)
- *(Optional)* An **OpenAI-compatible API endpoint & key** for Stage 10 automated executive report generation

<a name="installation--usage"></a>
## 🚀 Installation & Usage

### Option A: Run in Google Colab (Recommended)

1. Upload [`clustering-kemiskinan.ipynb`](./clustering-kemiskinan.ipynb) to [Google Colab](https://colab.research.google.com/).
2. Upload your dataset to `/content/Klasifikasi Tingkat Kemiskinan di Indonesia.csv`.
3. Update the `base_url`, `api_key`, and `MODEL_NAME` in **Stage 0** if you are using your own LLM provider.
4. Run all cells sequentially (**Runtime ➔ Run all**).

### Option B: Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/clustering-kemiskinan.git
cd clustering-kemiskinan

# 2. (Recommended) Create and activate a virtual environment
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

# 3. Install required Python packages
pip install openai pandas openpyxl matplotlib seaborn scipy scikit-learn jupyter

# 4. Launch Jupyter Notebook
jupyter notebook clustering-kemiskinan.ipynb
```

> **Note:** When running locally, update the dataset path in **Stage 1** (`pd.read_csv(...)`) from `/content/Klasifikasi Tingkat Kemiskinan di Indonesia.csv` to your local CSV path.

<a name="configuration"></a>
## ⚙️ Configuration

Stage 0 and Stage 10 in [`clustering-kemiskinan.ipynb`](./clustering-kemiskinan.ipynb) configure the OpenAI-compatible client directly in the notebook:

| Parameter | Location | Default in Notebook | Description |
| :--- | :--- | :--- | :--- |
| `base_url` | Stage 0 | Custom router URL | Base URL for the OpenAI-compatible chat completions endpoint. |
| `api_key` | Stage 0 | Placeholder / custom key | API key used to authenticate requests to the LLM server. |
| `MODEL_NAME` | Stage 0 | `kr/claude-sonnet-4.5-agentic` | Model identifier used for Stage 0 connection test and Stage 10 reporting. |
| Dataset Path | Stage 1 | `/content/Klasifikasi Tingkat Kemiskinan di Indonesia.csv` | Path to the semicolon-delimited (`;`) CSV dataset. |

<a name="pipeline-overview"></a>
## 🔄 Pipeline Overview

The notebook executes a 10-stage analytical workflow:

1. **Stage 0 — Setup AI & Environment:** Installs dependencies and verifies LLM API connectivity.
2. **Stage 1 — Data Collection:** Loads the semicolon-delimited CSV (`999 rows × 13 columns`).
3. **Stage 2 — Data Understanding:** Inspects data types, missing values, and sample records.
4. **Stage 3 — Data Cleaning:** Drops all-NaN rows, converts comma-formatted numbers to `float`, and removes Z-Score outliers (`|z| < 3`), yielding `476` records.
5. **Stage 4 — Exploratory Data Analysis (EDA):** Computes descriptive statistics, Pearson correlation matrix, and target class distribution.
6. **Stage 5 & 6 — Preprocessing & Feature Engineering:** Creates `Rasio_Pengangguran_AngkatanKerja` and `Kategori_IPM`, then standardizes 10 clustering features with `StandardScaler`.
7. **Stage 7 & 8 — Modeling & Evaluation:** Fits `KMeans(n_clusters=2, random_state=42, n_init=10)`, computes Silhouette Score (`0.3015`), crosstab matrix, and cluster means.
8. **Stage 9 — Visualization:** Generates and saves the scatter plot (`clustering_kemiskinan.png` / [`result/clustering.png`](./result/clustering.png)).
9. **Stage 10 — Reporting & Conclusion:** Generates the AI executive report saved in [`result/report.md`](./result/report.md).

<a name="project-structure"></a>
## 📁 Project Structure

```text
clustering-kemiskinan/
├── clustering-kemiskinan.ipynb   # Main 10-stage K-Means clustering & AI reporting notebook
└── result/
    ├── clustering.png            # Scatter plot of K-Means clustering results (Expenditure vs IPM)
    └── report.md                 # AI-generated executive report & policy recommendations
```

<a name="privacy--security"></a>
## 🔒 Privacy & Security

- **API Credentials:** Stage 0 in [`clustering-kemiskinan.ipynb`](./clustering-kemiskinan.ipynb) initializes an `OpenAI` client with `base_url` and `api_key`. Before pushing to a public repository, replace any hardcoded key with an environment variable (e.g., `os.environ["OPENAI_API_KEY"]`) and rotate exposed credentials.
- **Data Transmission:** Stage 10 sends only aggregated statistical summaries (descriptive stats, correlation matrix, crosstab, cluster means, and Silhouette Score) to the configured LLM endpoint—not raw row-level records.

<p align="right"><a href="#-english-documentation">⬆️ Back to Top</a></p>

---

<a name="-dokumentasi-bahasa-indonesia"></a>
# 🇮🇩 Dokumentasi Bahasa Indonesia

> **Indonesia Poverty Clustering** adalah notebook analisis data *end-to-end* untuk analis, peneliti, dan pengambil kebijakan dalam memetakan pola kemiskinan multidimensi di tingkat Kabupaten/Kota di Indonesia, melampaui pengukuran metrik tunggal (`P0`).

### Daftar Isi
- [Fitur Utama](#-fitur-utama)
- [Hasil Clustering & Visualisasi](#-hasil-clustering--visualisasi)
- [Prasyarat Sistem](#-prasyarat-sistem)
- [Instalasi & Penggunaan](#-instalasi--penggunaan)
- [Konfigurasi](#konfigurasi-id)
- [Ringkasan Pipeline](#-ringkasan-pipeline)
- [Struktur Proyek](#-struktur-proyek)
- [Privasi & Keamanan](#-privasi--keamanan)

<a name="-fitur-utama"></a>
## ✨ Fitur Utama

- 🧹 **Pembersihan Data & Penanganan Outlier Otomatis** — Mengonversi format angka desimal koma menjadi `float`, menghapus baris kosong, dan menyaring outlier ekstrem dengan metode Z-Score (`|z| < 3`), menyaring 514 wilayah awal menjadi 476 Kabupaten/Kota yang bersih.
- ⚙️ **Feature Engineering & Standardisasi** — Membuat fitur turunan `Rasio_Pengangguran_AngkatanKerja` dan `Kategori_IPM`, lalu menstandardisasi 10 indikator sosial-ekonomi menggunakan `StandardScaler` (`mean = 0`, `std = 1`).
- 🎯 **K-Means Clustering (`K = 2`)** — Mengelompokkan wilayah menjadi **Cluster 0 (Daerah Berkembang / Kemiskinan Rendah)** dan **Cluster 1 (Daerah Tertinggal / Kemiskinan Tinggi)**, divalidasi dengan label `Klasifikasi Kemiskinan` serta dievaluasi dengan Silhouette Score (`0.3015`).
- 📊 **Visualisasi Siap Publikasi** — Memetakan sebaran Pengeluaran per Kapita Disesuaikan terhadap Indeks Pembangunan Manusia (IPM) berdasarkan cluster.
- 🤖 **Pelaporan Eksekutif Berbantuan AI** — Mengirimkan ringkasan statistik, matriks korelasi Pearson, crosstab validasi, dan profil cluster ke endpoint LLM kompatibel OpenAI untuk menyusun laporan kebijakan terstruktur ([result/report.md](./result/report.md)).

<a name="-hasil-clustering--visualisasi"></a>
## 📈 Hasil Clustering & Visualisasi

![Hasil Clustering Kemiskinan K-Means](./result/clustering.png)

| Metrik / Indikator | Cluster 0 (Daerah Berkembang) | Cluster 1 (Daerah Tertinggal) |
| :--- | :---: | :---: |
| **Jumlah Wilayah** | 147 Kabupaten/Kota | 329 Kabupaten/Kota |
| **Rata-rata Kemiskinan (`P0`)** | 8.59% | 12.83% |
| **Indeks Pembangunan Manusia (IPM)** | 75.70 | 68.07 |
| **Pengeluaran per Kapita Disesuaikan** | Rp 12,50 Juta / tahun | Rp 9,40 Juta / tahun |
| **Rata-rata Lama Sekolah** | 9,72 tahun | 8,03 tahun |
| **Akses Sanitasi Layak** | 88.55% | 75.49% |
| **PDRB Harga Konstan** | Rp 32,08 Juta | Rp 10,29 Juta |

- **Silhouette Score:** `0.3015` (pemisahan *fair*, mencerminkan bahwa kemiskinan regional bersifat spektrum kontinu).
- **Korelasi Negatif Terkuat terhadap Kemiskinan (`P0`):** Pengeluaran per Kapita Disesuaikan (`r = -0.574`), IPM (`r = -0.546`), dan Umur Harapan Hidup (`r = -0.446`).

<a name="-prasyarat-sistem"></a>
## 📋 Prasyarat Sistem

- **Python** 3.x (diuji pada environment Python 3 Google Colab)
- **Jupyter Notebook / JupyterLab** atau **Google Colab**
- **File dataset:** `Klasifikasi Tingkat Kemiskinan di Indonesia.csv` (pemisah titik koma `;`, tidak disertakan di dalam repositori ini)
- *(Opsional)* **Endpoint & API key yang kompatibel dengan OpenAI** untuk Stage 10 pembuatan laporan eksekutif otomatis

<a name="-instalasi--penggunaan"></a>
## 🚀 Instalasi & Penggunaan

### Opsi A: Jalankan di Google Colab (Direkomendasikan)

1. Unggah [`clustering-kemiskinan.ipynb`](./clustering-kemiskinan.ipynb) ke [Google Colab](https://colab.research.google.com/).
2. Unggah dataset Anda ke `/content/Klasifikasi Tingkat Kemiskinan di Indonesia.csv`.
3. Perbarui `base_url`, `api_key`, dan `MODEL_NAME` pada **Stage 0** sesuai penyedia LLM Anda.
4. Jalankan seluruh sel secara berurutan (**Runtime ➔ Run all**).

### Opsi B: Jalankan Secara Lokal

```bash
# 1. Clone repositori
git clone https://github.com/<your-username>/clustering-kemiskinan.git
cd clustering-kemiskinan

# 2. (Direkomendasikan) Buat dan aktifkan virtual environment
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

# 3. Install package Python yang dibutuhkan
pip install openai pandas openpyxl matplotlib seaborn scipy scikit-learn jupyter

# 4. Buka Jupyter Notebook
jupyter notebook clustering-kemiskinan.ipynb
```

> **Catatan:** Saat menjalankan secara lokal, ubah path dataset pada **Stage 1** (`pd.read_csv(...)`) dari `/content/Klasifikasi Tingkat Kemiskinan di Indonesia.csv` ke lokasi file CSV di komputer Anda.

<a name="konfigurasi-id"></a>
## ⚙️ Konfigurasi

Stage 0 dan Stage 10 di [`clustering-kemiskinan.ipynb`](./clustering-kemiskinan.ipynb) mengatur client yang kompatibel dengan OpenAI langsung di dalam notebook:

| Parameter | Lokasi | Default di Notebook | Deskripsi |
| :--- | :--- | :--- | :--- |
| `base_url` | Stage 0 | URL router kustom | Base URL untuk endpoint chat completions yang kompatibel dengan OpenAI. |
| `api_key` | Stage 0 | Placeholder / key kustom | API key untuk autentikasi request ke server LLM. |
| `MODEL_NAME` | Stage 0 | `kr/claude-sonnet-4.5-agentic` | Nama model untuk tes koneksi Stage 0 dan pelaporan Stage 10. |
| Path Dataset | Stage 1 | `/content/Klasifikasi Tingkat Kemiskinan di Indonesia.csv` | Lokasi file dataset CSV berpemisah titik koma (`;`). |

<a name="-ringkasan-pipeline"></a>
## 🔄 Ringkasan Pipeline

Notebook menjalankan alur kerja analisis 10 tahap:

1. **Stage 0 — Setup AI & Environment:** Menginstal dependensi dan memverifikasi koneksi API LLM.
2. **Stage 1 — Data Collection:** Memuat file CSV berpemisah titik koma (`999 baris × 13 kolom`).
3. **Stage 2 — Data Understanding:** Memeriksa tipe data, missing values, dan sampel data awal.
4. **Stage 3 — Data Cleaning:** Menghapus baris kosong, mengubah format angka koma menjadi `float`, dan menyaring outlier Z-Score (`|z| < 3`) hingga tersisa `476` data.
5. **Stage 4 — Exploratory Data Analysis (EDA):** Menghitung statistik deskriptif, matriks korelasi Pearson, dan distribusi kelas asli.
6. **Stage 5 & 6 — Preprocessing & Feature Engineering:** Membuat fitur `Rasio_Pengangguran_AngkatanKerja` dan `Kategori_IPM`, lalu menstandardisasi 10 fitur clustering dengan `StandardScaler`.
7. **Stage 7 & 8 — Modeling & Evaluation:** Melatih `KMeans(n_clusters=2, random_state=42, n_init=10)`, menghitung Silhouette Score (`0.3015`), matriks crosstab, dan rata-rata profil cluster.
8. **Stage 9 — Visualization:** Membuat dan menyimpan scatter plot (`clustering_kemiskinan.png` / [`result/clustering.png`](./result/clustering.png)).
9. **Stage 10 — Reporting & Conclusion:** Menghasilkan laporan eksekutif AI yang tersimpan pada [`result/report.md`](./result/report.md).

<a name="-struktur-proyek"></a>
## 📁 Struktur Proyek

```text
clustering-kemiskinan/
├── clustering-kemiskinan.ipynb   # Notebook utama 10-stage K-Means clustering & pelaporan AI
└── result/
    ├── clustering.png            # Grafik scatter plot hasil K-Means clustering (Pengeluaran vs IPM)
    └── report.md                 # Laporan eksekutif & rekomendasi kebijakan hasil AI
```

<a name="-privasi--keamanan"></a>
## 🔒 Privasi & Keamanan

- **Kredensial API:** Stage 0 pada [`clustering-kemiskinan.ipynb`](./clustering-kemiskinan.ipynb) menginisialisasi client `OpenAI` dengan `base_url` dan `api_key`. Sebelum melakukan push ke repositori publik, ganti API key yang tertulis langsung dengan environment variable (misalnya `os.environ["OPENAI_API_KEY"]`) dan lakukan rotasi kredensial jika diperlukan.
- **Pengiriman Data:** Stage 10 hanya mengirimkan ringkasan statistik agregat (statistik deskriptif, matriks korelasi, crosstab, rata-rata cluster, dan Silhouette Score) ke endpoint LLM—bukan data mentah per baris.

<p align="right"><a href="#-dokumentasi-bahasa-indonesia">⬆️ Kembali ke Atas</a></p>

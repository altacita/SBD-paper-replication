# Project SBD — Paper Replication

Small-scale educational replication of the paper **"Detecting the Unseen: Micro-movement and Social Context Integration for Suspicious Behavior Detection"**.

> **Disclaimer:** This repository is a small-scale educational replication of *Detecting the Unseen: Micro-movement and Social Context Integration for Suspicious Behavior Detection*. All implementations and synthetic data tests are strictly for learning purposes and are not intended to validate the original paper's claims or be used in real-world surveillance systems.

---

## 👥 Pembagian Tugas

| No. | Anggota | Peran | Berkas Utama |
| :-: | :--- | :--- | :--- |
| 1 | **Kani** | Ketua, Integrator & Penulis Laporan | `README.md`, semua demo (penyamakan lingkungan), `docs/` |
| 2 | **Fahrul** | Fitur Geometri | `sbd_lib.py`, `uji_lib.py`, `sintetis.py` |
| 3 | **Sendhu** | Data & Ekstraksi Pose | `ekstrak_mediapipe.py`, `sintetis.py` |
| 4 | **Fachry** | Model PyTorch (Seluruh Model) | `model_torch.py`, `komponen_numpy.py`, `uji_komponen.py`, `alur_lengkap_numpy.py` |
| 5 | **Gibran** | Pelatihan & Evaluasi | `latih_torch.py`, `demo_rekonstruksi.py`, `demo_ks_dan_metrik.py` |

---

## 📁 Struktur Repositori

```text
sbd-paper-replication/
├── 01_data/                # Data & ekstraksi pose (ekstrak_mediapipe.py, sintetis.py)
├── 02_features/            # Fitur geometri (sbd_lib.py, uji_lib.py)
├── 03_model/               # Arsitektur model (model_torch.py, komponen_numpy.py, uji_komponen.py, alur_lengkap_numpy.py)
├── 04_training_eval/       # Pelatihan & evaluasi (latih_torch.py, demo_rekonstruksi.py, demo_ks_dan_metrik.py)
├── docs/                   # Laporan, slide, catatan asumsi, gambar hasil, dan lembar QC
├── .gitignore
├── requirements.txt
└── README.md

```

## 🚀 Prasyarat & Instalasi

1. Clone repositori ini:
```bash
git clone [https://github.com/](https://github.com/)<username>/<nama-repo>.git
cd <nama-repo>

```


2. Buat virtual environment (disarankan) dan aktifkan:
```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/macOS:
source .venv/bin/activate

```


3. Install seluruh dependensi:
```bash
pip install -r requirements.txt

```

---

## ▶️ Urutan Menjalankan Kode (Tahap 1)

Seluruh anggota wajib memastikan lingkungan Python berjalan dengan urutan pengujian berikut:

```bash
python 02_features/uji_lib.py
python 04_training_eval/demo_rekonstruksi.py
python 04_training_eval/demo_ks_dan_metrik.py

```

Setelah model dan skrip pelatihan siap, jalankan demo pelatihan:

```bash
python 04_training_eval/latih_torch.py --demo

```

---

## 🔄 Aturan Kerja Bersama & Etika

* Gunakan **satu versi Python** dan **satu struktur folder** yang sama untuk seluruh anggota.
* Setiap hasil eksperimen wajib diberi label **`SINTETIS`** atau **`NYATA`**.
* Perekaman video subjek manusia hanya boleh dilakukan dengan **izin tertulis** (lihat Panduan **[P]** Bab 11, hlm. 25).
* Catat penggunaan *random seed* agar eksperimen dapat direproduksi.
* Catat penggunaan AI oleh masing-masing anggota bila diwajibkan oleh ketentuan tugas.

---

## 📚 Referensi & Dokumen Terkait

* **Paper Utama:** *Detecting the Unseen: Micro-movement and Social Context Integration for Suspicious Behavior Detection*
* **Panduan [P]:** `2. [P] Panduan Paper SBD.pdf` (Panduan Pemula)
* **Panduan [L]:** `3. [L] Lanjutan Panduan SBD.pdf` (Panduan Lanjutan)
* **Panduan [G]:** `4. [G] Gambar Arsitektur Panduan Paper SBD.pdf` (Bedah Gambar 2)
* **Dokumen Tim:** Brief & Pembagian Tugas Project SBD pada Google Drive bersama di folder Rancangan Project/Project 1: SBD.

```

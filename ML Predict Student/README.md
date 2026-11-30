# 🎓 Student Academic Dashboard

Dashboard interaktif berbasis **Streamlit** untuk menganalisis data akademik mahasiswa dan memprediksi status akademiknya (**Dropout**, **Enrolled**, atau **Graduate**) menggunakan Machine Learning.

Proyek ini adalah tugas UAS Machine Learning. Dataset yang dipakai adalah [Predict Students' Dropout and Academic Success](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success) (UCI ML Repository, id 697), berisi 4.424 mahasiswa dan 36 fitur.

---

## ✨ Fitur

### 📊 Tab Analisis Data
- Filter data berdasarkan **Gender** dan **Status Debtor** (sidebar)
- Metrik ringkas: total mahasiswa, rata-rata umur, persentase UKT lunas
- Visualisasi:
  - Bar chart status akademik (Target)
  - Scatter plot usia vs nilai semester 1
  - Pie chart distribusi gender
  - Histogram admission grade
- Preview 20 baris pertama dataset

### 🔮 Tab Prediksi Mahasiswa
- Form input 15 fitur mahasiswa (status pernikahan, pendidikan sebelumnya, nilai, umur, beasiswa, dll.)
- Tombol **Jalankan Prediksi** menampilkan hasil: 🎓 Graduate, 📘 Enrolled, atau ⚠️ Dropout

---

## 📁 Struktur Folder

```
Ml_ Predict Student/
├── app.py            # Aplikasi utama Streamlit (UI dashboard + form prediksi)
├── analisis.py       # Fungsi load model & prediksi
├── data.csv          # Dataset mahasiswa (pemisah ";")
├── UAS_ML.ipynb      # Notebook: EDA, preprocessing, training, evaluasi
├── model.pkl         # Model terlatih (Decision Tree)
├── scaler(4).pkl     # MinMaxScaler hasil fit pada data latih
├── pca(4).pkl        # PCA 12 komponen (dimuat, tapi tidak dipakai saat prediksi)
├── README.md         # Dokumentasi proyek
├── __init__.py
├── __pycache__/      # Cache Python (otomatis, abaikan)
└── venv/             # Virtual environment lokal (jangan di-upload)
```

---

## 🧠 Tentang Model

### Alur di Notebook (`UAS_ML.ipynb`)
1. **EDA**: cek dimensi, missing value (tidak ada), duplikat (tidak ada), distribusi target, visualisasi, dan analisis outlier (outlier tidak dihapus karena masih masuk akal)
2. **Preprocessing**: `LabelEncoder` pada target (Dropout=0, Enrolled=1, Graduate=2), pemilihan 15 fitur, split data 80:20 (`random_state=42`), dan `MinMaxScaler`
3. **Modeling & tuning** dengan `RandomizedSearchCV` (cv=5)

### Perbandingan Model

| Model | Akurasi (data uji) |
|---|---|
| **Decision Tree** (terbaik) | **73,11%** |
| Logistic Regression + PCA | 72,54% |
| KNN | 72,09% |

Parameter Decision Tree terbaik: `criterion=log_loss`, `max_depth=7`, `min_samples_split=10`, `min_samples_leaf=2`.

### 15 Fitur yang Digunakan
`Marital Status`, `Previous qualification`, `Previous qualification (grade)`, `Nacionality`, `Admission grade`, `Debtor`, `Tuition fees up to date`, `Gender`, `Scholarship holder`, `Age at enrollment`, `Curricular units 1st sem (approved)`, `Curricular units 1st sem (grade)`, `Curricular units 2nd sem (approved)`, `Curricular units 2nd sem (grade)`, `Unemployment rate`

> **Catatan:** Model paling akurat untuk kelas *Graduate* (recall 93%) dan *Dropout*, tetapi masih lemah untuk kelas *Enrolled* (recall 23%).

---

## 🚀 Instalasi & Menjalankan

### 1. Prasyarat
- Python 3.9 atau lebih baru

### 2. Install dependensi
```bash
pip install streamlit pandas matplotlib seaborn scikit-learn==1.6.1
```
> File `.pkl` dibuat dengan **scikit-learn 1.6.1**. Versi lain tetap bisa jalan tetapi akan memunculkan `InconsistentVersionWarning`.

### 3. Siapkan dataset
Aplikasi membaca file `data.csv` (pemisah `;`) dari folder yang sama dengan `app.py`. Unduh dari [UCI Repository](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success), ganti nama menjadi `data.csv`, lalu letakkan di dalam folder `nyeh/`. Pastikan kolom target bernama `Target` dan pemisahnya `;`.

### 4. Jalankan aplikasi
Jalankan dari **dalam folder** `nyeh/` agar file model dan dataset terbaca:
```bash
cd nyeh
streamlit run app.py
```
Buka `http://localhost:8501` di browser.

---

## 🔧 Cara Kerja Prediksi

```
Input form → DataFrame → urutkan kolom sesuai scaler → MinMaxScaler → Decision Tree → label
```

Label hasil: `0 = Dropout`, `1 = Enrolled`, `2 = Graduate`.

---

## ⚠️ Catatan Penting

- Nama kolom `Nacionality` (ejaan asli dataset) sengaja dipertahankan agar cocok dengan scaler.
- `pca(4).pkl` dimuat oleh `analisis.py` tetapi tidak dipakai, karena model final dilatih langsung pada data hasil scaling (tanpa PCA).
- Nama file `scaler(4).pkl` dan `pca(4).pkl` dipakai langsung di kode; jika diganti nama, ubah juga di `analisis.py`.
- Hasil prediksi hanya alat bantu analisis, bukan keputusan akhir terhadap mahasiswa.

---

## 🛠️ Teknologi
Python · Streamlit · Pandas · Matplotlib · Seaborn · scikit-learn

## 👤 Pembuat
Nasya Kiara Putri, Tugas UAS Machine Learning.

© 2026 Student Academic Dashboard

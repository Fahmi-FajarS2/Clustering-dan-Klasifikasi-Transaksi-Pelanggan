# Clustering-dan-Klasifikasi-Transaksi-Pelanggan
Machine Learning project for customer transaction segmentation using K-Means Clustering and classification using Decision Tree and Random Forest with hyperparameter tuning.


# Customer Transaction Clustering and Classification

Proyek Machine Learning untuk menganalisis pola transaksi pelanggan menggunakan metode K-Means Clustering dan klasifikasi dengan Decision Tree serta Random Forest. Proyek ini bertujuan mengelompokkan data transaksi berdasarkan karakteristiknya, kemudian membangun model untuk memprediksi hasil pengelompokan tersebut.

## Gambaran Umum Proyek

Memahami pola transaksi pelanggan dapat membantu mengidentifikasi karakteristik dan perilaku transaksi yang berbeda.

Proyek ini terdiri dari dua tahapan utama:

1. **Clustering:** Mengelompokkan data transaksi menggunakan algoritma K-Means berdasarkan kemiripan karakteristik data.
2. **Klasifikasi:** Membangun model Decision Tree dan Random Forest untuk memprediksi label cluster yang dihasilkan dari proses K-Means.

Selain itu, proyek ini mencakup proses eksplorasi data, pembersihan data, preprocessing, visualisasi, evaluasi model, dan optimasi hyperparameter.

## Tujuan Proyek

- Memahami pola dan karakteristik data transaksi pelanggan.
- Melakukan eksplorasi, pembersihan, dan persiapan data.
- Menerapkan algoritma K-Means untuk mengelompokkan data transaksi.
- Menganalisis karakteristik dari setiap kelompok yang terbentuk.
- Membangun model klasifikasi menggunakan Decision Tree dan Random Forest.
- Membandingkan performa model berdasarkan metrik evaluasi.
- Melakukan optimasi model menggunakan GridSearchCV.

## Dataset

Dataset yang digunakan berisi catatan transaksi keuangan dengan informasi mengenai aktivitas transaksi, karakteristik pelanggan, dan kondisi rekening.

**Informasi Dataset:**
- Jumlah data awal: 2.512 baris.
- Jumlah data pada dataset klasifikasi: 1.945 baris.
- Fitur mencakup nominal transaksi, jenis transaksi, lokasi, saluran transaksi, usia pelanggan, pekerjaan, durasi transaksi, dan saldo rekening.

**Beberapa fitur yang digunakan:**

| Fitur | Keterangan |
|---|---|
| TransactionAmount | Nominal transaksi |
| TransactionType | Jenis transaksi, seperti kredit atau debit |
| Location | Lokasi transaksi |
| Channel | Saluran transaksi |
| CustomerAge | Usia pelanggan |
| CustomerOccupation | Pekerjaan pelanggan |
| TransactionDuration | Durasi transaksi |
| LoginAttempts | Jumlah percobaan login |
| AccountBalance | Saldo rekening |

## Metodologi

### 1. Eksplorasi dan Preprocessing Data

Tahap awal dilakukan untuk memahami karakteristik dataset dan mempersiapkan data sebelum digunakan dalam pemodelan.

Proses yang dilakukan meliputi:
- Exploratory Data Analysis (EDA).
- Pemeriksaan missing values dan data duplikat.
- Penghapusan kolom identitas dan tanggal yang tidak digunakan.
- Mengubah data kategorikal menggunakan Label Encoding.
- Melakukan standarisasi data numerik menggunakan StandardScaler.

### 2. K-Means Clustering

Algoritma K-Means digunakan untuk mengelompokkan data transaksi berdasarkan kemiripan karakteristiknya.

Tahapan yang dilakukan:
- Menentukan jumlah cluster menggunakan metode Elbow dan Silhouette.
- Menerapkan K-Means dengan 3 cluster.
- Mengevaluasi hasil clustering menggunakan Silhouette Score.
- Menggunakan Principal Component Analysis (PCA) untuk reduksi dimensi dan visualisasi.
- Menganalisis karakteristik setiap cluster berdasarkan statistik deskriptif.

**Hasil Clustering:**
- Jumlah cluster: 3
- Silhouette Score: 0,4963

### 3. Klasifikasi

Label cluster yang dihasilkan dari K-Means digunakan sebagai target dalam proses klasifikasi.

Algoritma yang digunakan:
- Decision Tree Classifier
- Random Forest Classifier

Pembagian dataset:
- Data training: 80%
- Data testing: 20%

Pembagian data menggunakan stratifikasi untuk mempertahankan proporsi kelas pada data training dan testing.

### 4. Hyperparameter Tuning

GridSearchCV digunakan untuk mencari kombinasi parameter terbaik pada model Random Forest.

Parameter yang diuji meliputi:
- `n_estimators`: 50, 100, 150
- `max_depth`: None, 10, 20
- `min_samples_split`: 2, 5, 10

Cross-validation: 5 folds.

## Hasil Evaluasi Model

Evaluasi model klasifikasi dilakukan menggunakan Accuracy, Precision, Recall, dan F1-Score.

### Perbandingan Performa Model

| Model | Accuracy | Macro F1-Score |
|---|---:|---:|
| Decision Tree | 96% | 95% |
| Random Forest | 99% | 99% |
| Random Forest (Tuning) | 99% | 99% |

**Model dengan performa terbaik:** Random Forest setelah proses hyperparameter tuning.

Hasil pengujian menunjukkan bahwa Random Forest menghasilkan performa klasifikasi lebih tinggi dibandingkan Decision Tree. Setelah proses tuning, model tetap memperoleh akurasi sekitar 99% pada data pengujian.

## Teknologi dan Library

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Yellowbrick
- Joblib
- Jupyter Notebook

## Struktur Repository

```text
customer-transaction-clustering-classification/
│
├── notebooks/
│   ├── 01_customer_transaction_clustering.ipynb
│   └── 02_customer_transaction_classification.ipynb
│
├── data/
│   ├── data_clustering.csv
│   └── data_clustering_inverse.csv
│
├── models/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Temuan Utama

- K-Means berhasil membentuk tiga kelompok berdasarkan karakteristik data transaksi.
- Proses clustering menghasilkan Silhouette Score sebesar 0,4963.
- Random Forest memiliki performa lebih baik dibandingkan Decision Tree dalam memprediksi label cluster.
- Hyperparameter tuning menggunakan GridSearchCV mempertahankan akurasi klasifikasi sekitar 99%.

## Keterbatasan Proyek

Target klasifikasi dalam proyek ini berasal dari hasil pengelompokan K-Means, bukan dari label fraud atau penipuan yang telah diverifikasi secara independen.

Oleh karena itu, hasil klasifikasi menunjukkan kemampuan model dalam memprediksi keanggotaan cluster, bukan kemampuan mendeteksi transaksi penipuan yang sebenarnya.

Selain itu, hasil clustering dapat dipengaruhi oleh pemilihan fitur, metode preprocessing, dan jumlah cluster yang digunakan.

## Pembelajaran yang Diperoleh

Melalui proyek ini, beberapa kemampuan yang dipelajari dan diterapkan meliputi:

- Eksplorasi dan preprocessing data.
- Penerapan Unsupervised Learning menggunakan K-Means.
- Penerapan Supervised Learning menggunakan Decision Tree dan Random Forest.
- Evaluasi dan perbandingan performa model.
- Optimasi hyperparameter menggunakan GridSearchCV.
- Analisis dan interpretasi hasil Machine Learning.

---

**Jenis Proyek:** Machine Learning | Data Science

**Pengembang:** Fahmi Fajar Maulana

**Platform Pembelajaran:** Dicoding – Belajar Machine Learning Pemula

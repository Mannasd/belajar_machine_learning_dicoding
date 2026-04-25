# Machine Learning Project - Dicoding Submission

## Overview

Proyek ini merupakan implementasi pembelajaran machine learning yang mencakup tahapan analisis data, pemodelan, serta evaluasi model. Tujuan utama dari proyek ini adalah untuk memahami alur kerja machine learning secara end-to-end, mulai dari eksplorasi data hingga menghasilkan model yang dapat digunakan untuk prediksi.

## Objectives

* Melakukan eksplorasi data untuk memahami karakteristik dataset
* Mengidentifikasi pola atau hubungan antar fitur
* Membangun model machine learning untuk clustering dan klasifikasi
* Mengevaluasi performa model menggunakan metrik yang sesuai

## Dataset

Dataset yang digunakan berasal dari modul pembelajaran Dicoding. Dataset ini berisi sejumlah fitur numerik dan kategorikal yang digunakan untuk melakukan analisis dan pemodelan.

Catatan:

* Dataset tidak disertakan dalam repository jika memiliki ukuran besar
* Pastikan dataset tersedia di direktori yang sesuai sebelum menjalankan kode

## Project Structure

```
belajar_machine_learning_dicoding/
│
├── data/                # Dataset (raw / processed)
├── notebooks/          # Notebook untuk eksplorasi dan eksperimen
├── models/             # Model yang telah dilatih
├── README.md           # Dokumentasi proyek
└── .gitignore          # File yang diabaikan oleh git
```

## Workflow

1. Data Understanding
   Memahami struktur dataset, tipe data, serta distribusi fitur

2. Data Preprocessing

   * Menangani missing values
   * Encoding variabel kategorikal
   * Normalisasi atau standarisasi data

3. Exploratory Data Analysis (EDA)

   * Visualisasi distribusi data
   * Analisis korelasi antar fitur
   * Identifikasi pola awal

4. Modeling

   * Clustering menggunakan algoritma seperti K-Means
   * Klasifikasi menggunakan algoritma seperti Random Forest atau algoritma lainnya

5. Evaluation

   * Clustering: Silhouette Score atau metode evaluasi lainnya
   * Klasifikasi: Accuracy, Precision, Recall, dan F1-Score

## Results

Hasil yang diperoleh dari proyek ini meliputi:

* Model clustering yang mampu mengelompokkan data ke dalam beberapa segmen
* Model klasifikasi dengan performa yang cukup baik berdasarkan metrik evaluasi
* Insight dari data yang dapat digunakan untuk pengambilan keputusan

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib / Seaborn
* Jupyter Notebook

## Installation

1. Clone repository:

```
git clone https://github.com/Mannasd/belajar_machine_learning_dicoding.git
```

2. Masuk ke direktori proyek:

```
cd belajar_machine_learning_dicoding
```

3. Install dependencies:

```
Just Follow The Notebook
```

## Usage

just run the notebook.ipynb

## Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1-Score
* Silhouette Score (untuk clustering)

## Future Improvements

* Hyperparameter tuning untuk meningkatkan performa model
* Implementasi pipeline machine learning yang lebih terstruktur
* Deployment model menggunakan aplikasi web (misalnya Streamlit)
* Penambahan dataset yang lebih kompleks

## Author

Muhammad Annas Darunnaja

## License

Proyek ini dibuat untuk tujuan pembelajaran dan pengembangan portofolio.

# Analisis Reduksi Dimensi (PCA & t-SNE) pada Data Penjualan Video Game

## 📌 Deskripsi Proyek
Proyek ini bertujuan untuk mendemonstrasikan penerapan teknik reduksi dimensi pada dataset **Video Game Sales**. Terdapat dua metode utama yang diimplementasikan dan dianalisis dalam proyek ini, yaitu **Principal Component Analysis (PCA)** dan **t-Distributed Stochastic Neighbor Embedding (t-SNE)**. 

Melalui teknik-teknik ini, kita mereduksi fitur-fitur berdimensi tinggi menjadi ruang 2 dimensi untuk tujuan visualisasi data dan eksplorasi pola. Kita juga melakukan rekayasa fitur dengan membuat variabel target klasifikasi (`is_popular`) berdasarkan nilai median dari penjualan global.

## 📊 Dataset
Dataset yang digunakan dalam proyek ini diunduh langsung dari Kaggle:
- **Sumber:** [anandshaw2001/video-game-sales](https://www.kaggle.com/datasets/anandshaw2001/video-game-sales)
- **Atribut Utama:** Rank, Name, Platform, Year, Genre, Publisher, NA_Sales, EU_Sales, JP_Sales, Other_Sales, Global_Sales.

## ⚙️ Alur Kerja (Workflow)
1. **Pemuatan Data (Data Loading):** Menggunakan `kagglehub` untuk mengunduh dan membaca dataset `vgsales.csv`.
2. **Pra-pemrosesan Data (Data Preprocessing):**
   - Pembuatan variabel target klasifikasi: `is_popular` (1 jika `Global_Sales` > median, 0 jika sebaliknya).
   - Penanganan nilai kosong (Missing Values): Mengisi kekosongan pada kolom `Year` dengan nilai median.
   - Penghapusan kolom yang tidak relevan untuk fitur pemodelan.
   - *One-Hot Encoding* untuk variabel kategorikal.
3. **Pembagian dan Penskalaan Data:**
   - Membagi data menjadi himpunan pelatihan (train) dan pengujian (test).
   - Melakukan standarisasi data menggunakan `StandardScaler` agar algoritma jarak (seperti PCA dan t-SNE) bekerja secara optimal.
4. **Penerapan PCA:**
   - Mereduksi dimensi data menjadi 2 *Principal Components*.
   - Memvisualisasikan hasil proyeksi untuk melihat bagaimana komponen utama membedakan kelas target.
5. **Penerapan t-SNE:**
   - Mereduksi data berdimensi tinggi menjadi 2 komponen menggunakan t-SNE.
   - Memvisualisasikan *clustering* lokal untuk mengungkap pola tersembunyi yang bersifat non-linear.

## 🛠️ Teknologi dan Library yang Digunakan
- **Bahasa Pemrograman:** Python
- **Library Data Science:** 
  - `pandas` & `numpy` (Manipulasi Data)
  - `scikit-learn` (Preprocessing, PCA, t-SNE, Modeling)
  - `matplotlib` & `seaborn` (Visualisasi Data)
  - `kagglehub` (Pengunduhan dataset)

## 🚀 Cara Menjalankan Proyek
1. Pastikan Anda telah menginstal Python dan Jupyter Notebook (atau Google Colab).
2. Instal library yang dibutuhkan dengan menjalankan perintah berikut di terminal:
   ```bash
   pip install pandas scikit-learn matplotlib seaborn kagglehub

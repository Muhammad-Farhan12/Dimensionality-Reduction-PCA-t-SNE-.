# Prediksi Popularitas Video Game (Klasifikasi Machine Learning)

## Deskripsi Kasus
Repositori ini berisi pengerjaan proyek *Machine Learning* untuk mengklasifikasikan tingkat popularitas video game. Dataset asli menyimpan angka penjualan global (`Global_Sales`) yang bersifat kontinu (masalah regresi). Namun, untuk keperluan tugas klasifikasi ini, dilakukan *Feature Engineering* untuk mengubah masalah regresi menjadi klasifikasi biner. 

Kami membuat variabel target baru bernama `is_popular`, di mana sebuah game dikategorikan sebagai **Populer (1)** jika angka penjualannya berada di atas nilai median, dan **Tidak Populer (0)** jika berada di bawah nilai median. Tujuan utama dari model ini adalah memprediksi apakah sebuah rilis game baru berpotensi laris di pasaran berdasarkan fitur-fitur pendukungnya (seperti Genre, Platform, dll).

## Dataset
Dataset yang digunakan diambil dari Kaggle: [Video Game Sales (anandshaw2001)](https://www.kaggle.com/datasets/anandshaw2001/video-game-sales).
Dataset ini memuat data penjualan game, platform rilis, tahun rilis, genre, serta penerbit (publisher).

## Langkah-langkah Pengerjaan (Pipeline)
1. **Data Preprocessing:** Penanganan *missing values* dan penghapusan kolom yang tidak relevan untuk prediksi (seperti nama game).
2. **Feature Engineering:** - Pembuatan target klasifikasi `is_popular` menggunakan nilai median dari `Global_Sales`.
   - Mengubah data kategorikal (seperti `Platform` dan `Genre`) menjadi format numerik menggunakan teknik *One-Hot Encoding*.
3. **Data Splitting & Scaling:** Membagi data menjadi *Training Set* dan *Test Set*, serta melakukan standardisasi fitur (StandardScaler).
4. **Modeling:** Melatih data menggunakan algoritma klasifikasi (Logistic Regression / Support Vector Machine).

## Hasil dan Evaluasi
Berdasarkan hasil pengujian model pada *Test Set*, model klasifikasi berhasil mendapatkan performa sebagai berikut:
- **Akurasi:** [Masukkan persentase akurasi di sini, misal: 85%]
- **Confusion Matrix Analysis:** Model berpotensi mengalami sedikit kesalahan pada *False Positive* (menebak game populer, padahal aslinya tidak laku) atau *False Negative*. Secara keseluruhan, model sudah cukup baik dalam membedakan karakteristik game yang sukses di pasaran secara global.

---
*Dibuat menggunakan Python di Google Colab.*

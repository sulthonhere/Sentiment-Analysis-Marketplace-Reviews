# Analisis Sentimen Ulasan Aplikasi Marketplace Indonesia

## Ringkasan Proyek

Proyek ini bertujuan untuk menganalisis sentimen dari 3.000 ulasan pengguna aplikasi marketplace di Indonesia untuk mendapatkan wawasan yang dapat ditindaklanjuti. Analisis ini mencakup klasifikasi sentimen umum, evaluasi kinerja per aspek (Layanan, Fitur, Kebermanfaatan, Bisnis), identifikasi pendorong sentimen, dan analisis akar masalah menggunakan N-gram.

**Tools yang Digunakan:**
* Google Collab
* IBM AI Model (granite-3.2-8b-instruct)
* Scikit-Learn
* Matplotlib & Seaborn

## Tautan Dataset Mentah

Dataset yang digunakan adalah ulasan aplikasi marketplace Indonesia yang dikumpulkan dari Google Play Store antara Mei 2022 dan Februari 2023.
* **Datasets:** [Indonesia Marketplace application Reviews on Kaggle](https://www.kaggle.com/datasets/bagusperdanayusuf/marketplace-application-in-indonesia-reviews)

## Wawasan & Temuan Utama

Analisis menunjukkan gambaran sentimen pengguna yang terpolarisasi.

* **Sentimen Umum Cenderung Negatif:** Secara keseluruhan, ulasan negatif (53.0%) lebih banyak daripada ulasan positif (46.4%), menghasilkan Net Sentiment Score sebesar **-6.6%**.
* **Kekuatan Utama pada `Kebermanfaatan`:** Aspek `Kebermanfaatan` memiliki skor rata-rata tertinggi (+0.18) dan menjadi pendorong kepuasan utama dengan 564 ulasan positif. Frasa pujian yang sering muncul adalah **"sangat membantu"** dan **"sangat mudah"**.
* **Kelemahan Kritis pada `Fitur`:** Aspek `Fitur` memiliki skor rata-rata terendah (-0.047) dan menjadi sumber keluhan terbanyak dengan 509 ulasan negatif. Keluhan utama terkait fitur adalah frasa seperti **"tidak bisa"** dan **"tidak ada"**.
* **Rekomendasi Utama:** Prioritas perbaikan harus difokuskan pada masalah teknis di aspek `Fitur`, sambil terus memperkuat dan memanfaatkan keunggulan pada aspek `Kebermanfaatan` dalam strategi produk dan pemasaran.

## Penjelasan Dukungan AI

Dalam proyek ini, model AI **IBM Granite** secara spesifik digunakan hanya untuk satu tahap, yaitu **proses klasifikasi sentimen awal**. Model ini bertugas membaca kolom "content" dari setiap ulasan dan melabelinya sebagai Positif, Netral, atau Negatif. Proses analisis lainnya, seperti perhitungan skor rata-rata, korelasi, dan analisis N-gram, menggunakan library data science standar seperti Scikit-learn dan Pandas.

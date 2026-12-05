# Analisis Sentimen Ulasan Aplikasi DANA menggunakan SVM

Proyek ini bertujuan untuk melakukan analisis sentimen terhadap ulasan pengguna aplikasi DANA yang diambil (scraping) dari Google Play Store. Analisis ini menggunakan algoritma Support Vector Machine (SVM) untuk mengklasifikasikan ulasan menjadi sentimen positif dan negatif.

## Struktur Direktori

- **`Scraping/`**: Berisi skrip Python (`scrape_dana_reviews.py`) untuk mengambil ulasan dari Google Play Store, serta dataset hasil scraping (`dana_reviews_negatif.csv`, `dana_reviews_positif.csv`, `dana_reviews_semua.csv`).
- **`SVM_Gabungan.ipynb`**: Jupyter Notebook yang berisi alur lengkap prapemrosesan teks (text preprocessing), ekstraksi fitur (TF-IDF), pelatihan model Support Vector Machine (SVM), dan evaluasi model.
- **Laporan penelitian** (`Laporan_kelompok4_KelasF.docx`): metodologi, analisis, dan hasil penelitian. Tersedia di [Releases](https://github.com/Emil-02/UAS_Rekayasa_Komputasional/releases/tag/laporan) agar repositori tetap ringan.
- **`grafik_perbandingan.png`**: Visualisasi alur kerja dan hasil evaluasi.
- **`sampel_untuk_validasi_manual.csv`**: Data sampel yang digunakan untuk keperluan validasi model secara manual.

## Metodologi

1. **Pengumpulan Data**: Scraping ulasan menggunakan `google-play-scraper`.
2. **Prapemrosesan Data (Preprocessing)**: Meliputi Case Folding, Cleaning, Tokenisasi, Normalisasi, Stopword Removal, dan Stemming.
3. **Pembobotan Kata**: Menggunakan TF-IDF (Term Frequency - Inverse Document Frequency).
4. **Pemodelan**: Menggunakan algoritma Support Vector Machine (SVM).
5. **Evaluasi**: Mengukur akurasi, presisi, recall, dan f1-score dari model yang dibuat.

## Cara Menjalankan

1. Lakukan instalasi pustaka yang dibutuhkan (misal: `pandas`, `scikit-learn`, `Sastrawi`, `google-play-scraper`).
2. Jalankan notebook `SVM_Gabungan.ipynb` langkah demi langkah.
3. Untuk melakukan scraping ulang, jalankan skrip di dalam folder `Scraping/`.

## Referensi

Berkas PDF jurnal tidak disertakan di repositori ini karena hak ciptanya milik penulis dan penerbit. Silakan unduh dari situs jurnal masing-masing.

1. Saputro, W. E., Yuana, H., & Puspitasari, W. D. (2023). Analisis Sentimen Pengguna Dompet Digital DANA pada Kolom Komentar Google Play Store dengan Metode Klasifikasi Support Vector Machine. *JATI (Jurnal Mahasiswa Teknik Informatika)*, 7(2).
2. Vamilina, V., & Novita, R. (2023). Analisis Sentimen E-Wallet Menggunakan Support Vector Machine Berbasis Particle Swarm Optimization. *Building of Informatics, Technology and Science (BITS)*, 5(1), 40–48. https://doi.org/10.47065/bits.v5i1.3526
3. Silalahi, W., & Hartanto, A. (2023). Klasifikasi Sentimen Support Vector Machine Berbasis Optimasi Menyambut Pemilu 2024. *Jurnal Riset Sains dan Teknologi*, 7(2), 245–255. https://doi.org/10.30595/jrst.v7i2.18133
4. Prananditaa, A. A. G. A., & Widiarthaa, I. M. (2025). Optimasi Metode Support Vector Machine (SVM) Mengunakan Particle Swarm Optimization pada Permasalahan Klasifikasi Diabetes. *JNATIA (Jurnal Nasional Teknologi Informasi dan Aplikasinya)*, 3(4), 879–888.
5. Alva, I. G. P., & Zuliarso, E. (2025). Analisis Sentimen Berdasarkan Ulasan Google Play Store pada Aplikasi DANA Menggunakan Metode Support Vector Machine (SVM). *Journal of Information Technology and Computer Science (INTECOMS)*, 8(5).
6. Cahya, I. T., Irma, A., Ali, I., Nurdiawan, O., & Martanto. (2026). Analisis Sentimen Ulasan Aplikasi DANA di Play Store Menggunakan Support Vector Machine. *JITET (Jurnal Informatika dan Teknik Elektro Terapan)*, 14(2). https://doi.org/10.23960/jitet.v14i2.9473

## Kontributor
- Kelompok 4 (Kelas F) - UAS Rekayasa Komputasional

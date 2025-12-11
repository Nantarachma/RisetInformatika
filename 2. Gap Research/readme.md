# Research Gap (Kesenjangan Penelitian)

## 1. Keterbatasan Algoritma Tradisional dan Deep Learning

- **Traditional ML (SVM, KNN):** Efektif pada dataset kecil, tetapi kinerja turun signifikan saat volume data meningkat dan gagal menangkap pola serangan rumit pada dimensi fitur tinggi. Kompleksitas komputasinya juga menjadi bottleneck untuk deteksi _real-time_.
- **Deep Learning:** Menawarkan akurasi tinggi, namun membutuhkan sumber daya perangkat keras besar (GPU) dan waktu pelatihan sangat lama, sehingga kurang pragmatis untuk infrastruktur dengan sumber daya terbatas.

## 2. Masalah Kualitas Dataset

- Banyak penelitian masih memakai dataset usang (mis. NSL-KDD) yang tidak lagi merepresentasikan pola serangan modern atau lalu lintas jaringan berkecepatan tinggi.
- Dataset **UNSW-NB15** lebih komprehensif, tetapi memiliki struktur fitur hibrida yang kompleks.

## 3. Kekurangan pada Studi Komparasi Sebelumnya

- **Kurangnya komparasi head-to-head:** Studi yang membandingkan LightGBM dan CatBoost secara mendalam pada UNSW-NB15 masih terbatas.
- **Pengabaian efisiensi fitur kategorikal:** Banyak studi luput membandingkan efisiensi penanganan fitur kategorikal kedua algoritma dalam satu kerangka uji.
- **Fokus hanya pada akurasi:** Sering kali biaya komputasi dan waktu pelatihan tidak dipertimbangkan, padahal krusial untuk implementasi _real-time_.

## 4. Analisis Gap dari Jurnal Terdahulu (5 Tahun Terakhir)

| Penelitian Terdahulu         | Fokus/Metode                           | Kesenjangan (Research Gap)                                                                                                     |
| ---------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Rashid et al. (2022)         | Stacking Ensemble (RF, GBM, XGBoost)   | Metode stacking kompleks dan komputasi berat; perlu solusi lebih ringan namun tetap akurat.                                    |
| Alsaffar et al. (2024)       | Hybrid Feature Selection & Stacking    | Stacked ensemble berat secara komputasi; penelitian ini memfokuskan efisiensi single model (LightGBM vs CatBoost).             |
| Soni et al. (2024)           | Ensemble Learning pada dataset TON_IoT | Dataset berbeda (TON_IoT); perlu uji ketangguhan LightGBM vs CatBoost pada UNSW-NB15 yang memiliki fitur kategorikal kompleks. |
| Ramadhan & Ashari (2024)     | Random Forest vs Decision Tree         | Masih algoritma generasi lama; perlu upgrade ke algoritma pohon berbasis gradient boosting yang lebih cepat dan akurat.        |
| Ricky Aurelius et al. (2024) | SVM dengan Seleksi Fitur               | SVM lambat pada dataset besar; perlu solusi LightGBM & CatBoost yang didesain untuk efisiensi tinggi pada big data.            |

## 5. Posisi Penelitian Ini

- Melakukan komparasi **LightGBM** dan **CatBoost** sebagai **single classifier** pada dataset **UNSW-NB15**.
- Menargetkan keseimbangan antara akurasi tinggi (mendekati performa ensemble) dan efisiensi waktu komputasi yang jauh lebih baik dibanding metode stacking atau algoritma konvensional.

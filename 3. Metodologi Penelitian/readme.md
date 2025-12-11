# Metodologi Penelitian

## 3.1 Alur Penelitian

Tahapan penelitian disusun untuk studi komparasi antara algoritma LightGBM dan CatBoost, dimulai dari studi literatur hingga penarikan kesimpulan berdasarkan evaluasi kinerja model.

## 3.2 Pengumpulan Data

- **Dataset**: UNSW-NB15 (sumber publik).
- **Karakteristik**: Mencakup trafik jaringan normal dan berbagai jenis serangan kontemporer.
- **Format**: File `.csv` yang telah melalui pra-pemrosesan awal (pre-processed).
- **Kelas Data**: Klasifikasi biner—label dipetakan menjadi dua kelas utama: _Normal_ dan _Serangan_.

## 3.3 Pra-Pemrosesan Data

- **Pembersihan Data**: Memeriksa dan menangani missing values serta duplikasi.
- **Penanganan Fitur Kategorikal**:
  - _LightGBM_: Encoding (Label/One-Hot) jika diperlukan atau memanfaatkan dukungan bawaan.
  - _CatBoost_: Fitur kategorikal dibiarkan asli, diproses dengan Ordered Target Statistics.
- **Pembagian Data**: Train/test split dengan proporsi yang ditentukan (mis. 80:20 atau 70:30).

## 3.4 Perancangan dan Implementasi Model

- **3.4.1 LightGBM**: Menggunakan GOSS untuk efisiensi pelatihan; implementasi via pustaka `lightgbm`.
- **3.4.2 CatBoost**: Fokus pada penanganan otomatis fitur kategorikal dan pencegahan overfitting via Ordered Boosting; implementasi via pustaka `catboost`.
- **3.4.3 Optimasi Hyperparameter**: Grid Search atau Random Search sederhana untuk mencari kombinasi parameter optimal kedua model.

## 3.5 Lingkungan Implementasi

- **Platform**: Google Colab (komputasi cloud).
- **Bahasa/Pustaka**: Python; evaluasi metrik dengan `scikit-learn`.

## 3.6 Evaluasi dan Analisis

- **Metrik Klasifikasi (Confusion Matrix)**:
  - Accuracy
  - Precision
  - Recall
  - F1-Score
- **Metrik Efisiensi Komputasi**:
  - Training Time
  - Inference Time

Analisis akhir membandingkan akurasi dan efisiensi waktu untuk menentukan algoritma yang lebih unggul bagi sistem deteksi intrusi modern.

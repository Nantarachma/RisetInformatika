# BAB I

## PENDAHULUAN

### 1.1 Latar Belakang

Pertumbuhan teknologi informasi dan komunikasi di era digital saat ini telah mencapai titik eskalasi yang sangat masif, terutama didorong oleh adopsi luas Internet of Things (IoT) dan komputasi awan (cloud computing). Transformasi digital ini tidak hanya mengubah cara manusia berinteraksi, tetapi juga memicu lonjakan volume lalu lintas data global yang menciptakan ekosistem digital yang saling terhubung erat. Ketergantungan masyarakat modern terhadap infrastruktur jaringan ini menjadikan ketersediaan dan integritas data sebagai aset yang sangat krusial. Namun, konektivitas tanpa batas ini secara inheren membuka celah kerentanan baru yang dapat dieksploitasi oleh pihak-pihak yang tidak bertanggung jawab. Akibatnya, infrastruktur jaringan modern kini tidak hanya dituntut untuk memiliki performa tinggi dalam transmisi data, tetapi juga harus memiliki ketahanan yang kuat terhadap ancaman eksternal yang terus mengintai stabilitas sistem.

Seiring dengan kemajuan infrastruktur teknologi tersebut, lanskap ancaman siber telah berevolusi menjadi jauh lebih kompleks, berbahaya, dan sulit diprediksi. Metode serangan kini tidak lagi bersifat sporadis atau manual, melainkan telah bermetamorfosis menjadi serangan yang terstruktur, otomatis, dan terdistribusi. Contoh nyata dari ancaman ini meliputi Distributed Denial of Service (DDoS), exploit celah keamanan, hingga malware polimorfik yang mampu mengubah kode dirinya sendiri untuk menghindari deteksi. Serangan-serangan canggih ini memiliki kemampuan untuk menyusup tanpa terdeteksi oleh mekanisme keamanan konvensional, seperti firewall standar yang hanya bekerja berdasarkan aturan statis. Dalam situasi ancaman yang dinamis ini, Intrusion Detection System (IDS) menjadi komponen imperatif sebagai garis pertahanan kedua yang bertugas memantau, mendeteksi, dan merespons anomali aktivitas dalam jaringan secara dini sebelum kerusakan fatal terjadi.

Tantangan fundamental yang dihadapi dalam pengembangan IDS modern adalah menyeimbangkan akurasi deteksi yang tinggi dengan efisiensi pemrosesan data berskala besar (Big Data). Metode pembelajaran mesin tradisional seperti Support Vector Machine (SVM) dan K-Nearest Neighbor (KNN) telah lama menjadi standar industri dalam dekade terakhir. Meskipun algoritma-algoritma ini terbukti cukup efektif pada dataset berukuran kecil, berbagai literatur terkini menunjukkan bahwa kinerjanya mengalami degradasi signifikan saat volume data meningkat. Ketika dihadapkan pada dimensi fitur yang tinggi dan aliran data jaringan yang sangat deras, algoritma klasik ini sering kali gagal menangkap pola serangan yang rumit. Selain itu, kompleksitas komputasi yang tinggi pada algoritma tradisional sering menyebabkan hambatan (bottleneck), sehingga menghambat kemampuan sistem untuk melakukan deteksi secara real-time.

Sebagai respons terhadap keterbatasan metode tradisional tersebut, pendekatan Deep Learning sempat menjadi tren utama dalam penelitian keamanan siber karena menawarkan akurasi yang superior. Model berbasis Deep Learning mampu mengenali pola non-linear yang sangat rumit dari data mentah, yang sebelumnya sulit dilakukan oleh metode konvensional. Namun, implementasi praktis Deep Learning pada lingkungan operasional sering kali terbentur oleh kendala sumber daya perangkat keras yang besar. Model ini menuntut ketersediaan infrastruktur berspesifikasi tinggi, seperti Graphics Processing Unit (GPU), serta memakan waktu pelatihan yang sangat lama hingga berhari-hari. Hal ini menjadikan solusi Deep Learning kurang pragmatis untuk diimplementasikan pada infrastruktur jaringan dengan sumber daya terbatas atau pada perangkat edge yang membutuhkan efisiensi daya.

Guna menjembatani kesenjangan antara inefisiensi metode tradisional dan beban komputasi Deep Learning, algoritma berbasis ensemble learning mulai mendapatkan perhatian serius dari para peneliti. Khususnya, kategori Gradient Boosting Decision Tree (GBDT) muncul sebagai solusi alternatif yang menjanjikan karena mampu menggabungkan kekuatan dari banyak model prediksi lemah. Pendekatan ini bekerja secara iteratif untuk memperbaiki kesalahan prediksi dari model sebelumnya, sehingga menghasilkan satu model akhir yang sangat kuat dan akurat. Karakteristik ini menawarkan keseimbangan optimal antara kecepatan eksekusi yang cepat dan akurasi prediksi yang tinggi. Keunggulan tersebut sangat relevan dengan kebutuhan sistem keamanan siber saat ini yang menuntut respons cepat terhadap intrusi tanpa mengorbankan ketepatan identifikasi serangan.

Dalam ranah pengembangan GBDT modern, terdapat dua algoritma yang membawa inovasi teknis signifikan untuk menangani data skala besar, yaitu **LightGBM** dan **CatBoost**. LightGBM memperkenalkan teknik **Gradient-based One-Side Sampling (GOSS)** yang berfungsi mempercepat proses pelatihan secara drastis dengan memprioritaskan data yang memiliki error besar. Di sisi lain, CatBoost hadir dengan keunggulan unik melalui metode **Ordered Target Statistics** yang dirancang khusus untuk menangani fitur kategorikal. Inovasi pada CatBoost ini memungkinkan pemrosesan data dilakukan secara otomatis tanpa perlu melalui tahap pra-pemrosesan rumit seperti one-hot encoding. Penghapusan tahap ini sangat penting karena teknik encoding tradisional sering kali membebani memori komputer dan memicu masalah _curse of dimensionality_ pada dataset jaringan.

Validitas dan relevansi hasil penelitian IDS juga sangat bergantung pada kualitas dataset yang digunakan sebagai tolok ukur evaluasi model. Hingga saat ini, masih banyak penelitian yang menggunakan dataset lama seperti NSL-KDD, padahal dataset tersebut dianggap sudah usang (obsolete) oleh komunitas ilmiah. Data pada NSL-KDD tidak lagi merepresentasikan karakteristik lalu lintas jaringan berkecepatan tinggi maupun pola serangan modern yang ada saat ini. Penggunaan data yang kadaluwarsa berisiko menghasilkan model yang terlihat akurat di laboratorium, namun gagal mendeteksi serangan nyata di lapangan. Oleh karena itu, penelitian ini mengadopsi dataset **UNSW-NB15** yang jauh lebih komprehensif karena mencakup sembilan keluarga serangan kontemporer. Dataset ini memiliki struktur fitur hibrida yang kompleks, menjadikannya standar benchmark yang realistis untuk mengevaluasi kinerja IDS masa kini.

Meskipun LightGBM dan CatBoost telah diterapkan secara terpisah dalam berbagai studi IDS, penelitian yang melakukan komparasi _head-to-head_ secara mendalam pada dataset UNSW-NB15 masih tergolong terbatas. Studi terdahulu sering kali luput membandingkan aspek efisiensi penanganan fitur kategorikal antara kedua algoritma ini dalam satu kerangka pengujian yang sama. Beberapa penelitian hanya berfokus pada akurasi akhir tanpa memperhitungkan biaya komputasi atau waktu pelatihan yang dibutuhkan, padahal aspek ini vital untuk implementasi real-time. Berdasarkan kesenjangan tersebut, penelitian ini bermaksud melakukan studi komparasi spesifik antara LightGBM dan CatBoost. Fokus utama penelitian adalah menganalisis kinerja kedua algoritma berdasarkan metrik klasifikasi serta efisiensi komputasi, guna memberikan rekomendasi teknis mengenai algoritma yang paling adaptif untuk sistem deteksi intrusi modern.

### 1.2 Rumusan Masalah

Berdasarkan latar belakang di atas, permasalahan utama penelitian ini adalah kebutuhan untuk menentukan algoritma gradient boosting yang paling optimal untuk IDS dengan data modern yang kompleks. Secara rinci:

1. Bagaimana perbandingan kinerja LightGBM dan CatBoost dalam mengklasifikasikan trafik normal dan serangan pada dataset UNSW-NB15 ditinjau dari metrik Accuracy, Precision, Recall, dan F1-Score?
2. Algoritma manakah yang lebih efisien dari segi waktu komputasi—durasi pelatihan (Training Time) dan waktu prediksi (Inference Time)—untuk sistem deteksi intrusi yang membutuhkan respons cepat?
3. Bagaimana efektivitas kedua algoritma tersebut dalam menangani karakteristik dataset UNSW-NB15 yang memiliki fitur kategorikal kompleks dan ketidakseimbangan kelas (class imbalance) tanpa menggunakan teknik resampling eksternal yang berat?

### 1.3 Batasan Masalah

1. **Dataset Penelitian**
   - Data menggunakan dataset UNSW-NB15 yang telah melalui pra-pemrosesan dan tersedia dalam format `.csv`.
   - Tidak membahas ekstraksi fitur mentah dari paket jaringan (pcap) maupun analisis protokol pada level paket.
2. **Skema Klasifikasi**
   - Klasifikasi biner (binary classification).
   - Target keluaran: Trafik Normal vs. Trafik Serangan (tanpa klasifikasi multi-class terhadap 9 keluarga serangan).
3. **Algoritma dan Metode**
   - Algoritma yang dibandingkan: LightGBM dan CatBoost.
   - Tidak melibatkan metode Deep Learning (CNN/RNN) atau ML tradisional lain (SVM/Naive Bayes).
4. **Lingkungan Implementasi**
   - Bahasa: Python.
   - Library: scikit-learn untuk evaluasi metrik; lightgbm dan catboost untuk pemodelan.
   - Eksperimen dijalankan di lingkungan cloud (Google Colab).
5. **Optimasi Model**
   - Hyperparameter tuning menggunakan Grid Search atau Random Search sederhana.

### 1.4 Tujuan Penelitian

1. **Mengimplementasikan Algoritma**: Menerapkan LightGBM dan CatBoost untuk klasifikasi biner pada UNSW-NB15 (normal vs. serangan).
2. **Optimasi Model**: Mendapatkan performa optimal melalui hyperparameter tuning (Grid Search atau Random Search).
3. **Evaluasi dan Komparasi**: Menganalisis dan membandingkan kinerja berdasarkan metrik (Accuracy, Precision, Recall, F1-Score) serta efisiensi waktu komputasi (training time) guna menentukan algoritma yang paling efektif.

### 1.5 Manfaat Penelitian

1. **Manfaat Teoretis**
   - Kontribusi pengetahuan: Bukti empiris perbandingan LightGBM vs. CatBoost untuk IDS pada dataset modern UNSW-NB15.
   - Referensi akademis: Menambah literatur penerapan ensemble learning (Gradient Boosting) untuk klasifikasi trafik jaringan biner.
2. **Manfaat Praktis**
   - Bagi praktisi keamanan siber: Rekomendasi algoritma yang lebih efisien (waktu komputasi) dan akurat untuk IDS real-time.
   - Bagi peneliti selanjutnya: Baseline/pembanding untuk pengembangan model IDS dengan algoritma lain atau optimasi lebih lanjut.
   - Bagi penulis: Memperdalam pemahaman implementasi ML dalam keamanan jaringan serta kemampuan teknis penggunaan LightGBM dan CatBoost.

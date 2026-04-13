# Laporan Final Data Preparation

## 1. Tujuan Tahap Data Preparation
Tahap Data Preparation bertujuan menyiapkan data agar layak digunakan pada proses modeling secara teknis dan metodologis. Fokus utama pada proyek ini adalah menguji dua skenario penting, yaitu penanganan missing value dan penanganan class imbalance. Walaupun data asli relatif bersih, simulasi tetap dilakukan sesuai instruksi tugas agar alur penanganan masalah data dapat diuji secara nyata sebelum masuk tahap pemodelan.

## 2. Ringkasan Data Input
Data input berasal dari hasil gabungan empat komoditas pada tahap Data Understanding, dengan variabel inti berupa tanggal, komoditas, dan harga_rp. Sebelum simulasi dilakukan, kondisi data asli menunjukkan tidak ada missing value dan tidak ada duplikasi. Kondisi ini menandakan kualitas data awal cukup baik, namun belum cukup untuk menguji kesiapan pipeline dalam menghadapi data bermasalah.

## 3. Proses Missing Value Imputation
### 3.1 Simulasi Missing Value
Simulasi missing value dilakukan sebesar 5 persen per komoditas secara acak pada kolom harga_rp. Pendekatan ini dipilih untuk meniru kondisi umum ketika data harga harian tidak tercatat lengkap pada sebagian tanggal.

### 3.2 Metode Imputasi yang Diuji
Empat metode imputasi diuji pada data simulasi, yaitu mean imputation, median imputation, forward fill ditambah backward fill, dan interpolasi linear. Pemilihan beberapa metode ini bertujuan membandingkan pendekatan berbasis rata-rata statistik dengan pendekatan berbasis kontinuitas deret waktu.

### 3.3 Metode Evaluasi
Evaluasi dilakukan dengan membandingkan nilai hasil imputasi terhadap nilai asli pada titik data yang sengaja dihilangkan. Metrik yang digunakan adalah MAE, karena metrik ini mudah diinterpretasikan sebagai rata-rata selisih absolut dalam satuan harga.

### 3.4 Hasil Terbaik per Komoditas
Berdasarkan hasil evaluasi pada file prep_best_imputation_per_komoditas.csv, metode terbaik untuk Bawang Merah adalah ffill_bfill dengan MAE 55.56, untuk Cabai Rawit Hijau ffill_bfill dengan MAE 0.00, untuk Cabai Rawit Merah ffill_bfill dengan MAE 1241.67, dan untuk Telur Ayam Ras interpolasi linear dengan MAE 119.91. Hasil ini menunjukkan bahwa metode imputasi terbaik tidak selalu sama untuk setiap komoditas, sehingga pendekatan per komoditas lebih tepat dibandingkan penggunaan satu metode tunggal untuk seluruh data.

## 4. Proses Class Imbalance
### 4.1 Pembentukan Label
Untuk kebutuhan analitik klasifikasi, label kelas_arah dibentuk dari return harian dengan ambang 1.5 persen. Data diberi label naik jika return melebihi 1.5 persen, turun jika return kurang dari -1.5 persen, dan stabil untuk kondisi di antara keduanya.

### 4.2 Distribusi Kelas Sebelum Balancing
Distribusi awal kelas pada file prep_class_distribution_before.csv menunjukkan ketimpangan yang sangat besar, yaitu stabil sebanyak 2528 data, turun 194 data, dan naik 174 data. Ketimpangan ini berisiko membuat model klasifikasi cenderung bias terhadap kelas mayoritas.

### 4.3 Metode Balancing yang Diterapkan
Untuk menangani ketimpangan tersebut, tiga pendekatan balancing diterapkan, yaitu Random Oversampling, Random Undersampling, dan Simple-SMOTE sebagai simulasi konsep SMOTE. Ketiga pendekatan ini dibandingkan untuk melihat dampaknya terhadap distribusi kelas akhir.

### 4.4 Hasil Distribusi Setelah Balancing
Hasil balancing menunjukkan bahwa Random Oversampling menghasilkan distribusi seimbang pada 2528 data per kelas, dan Simple-SMOTE juga menghasilkan distribusi seimbang pada jumlah yang sama. Sementara itu, Random Undersampling menyeimbangkan semua kelas pada 174 data per kelas. Dari hasil ini dapat dipahami bahwa oversampling dan simple-smote mempertahankan ukuran data yang besar, sedangkan undersampling memangkas data cukup besar walaupun distribusi menjadi seimbang.

## 5. Output Data Preparation
Seluruh hasil Data Preparation disimpan pada folder output untuk kebutuhan dokumentasi dan pengujian tahap modeling. File yang dihasilkan mencakup evaluasi imputasi, metode terbaik per komoditas, dataset hasil imputasi, serta distribusi kelas sebelum dan sesudah balancing pada tiap metode.

## 6. Keterkaitan ke Tahap Modeling
Keluaran tahap ini menyiapkan dua jalur modeling. Jalur utama adalah forecasting/regresi harga menggunakan data yang telah melalui proses imputasi. Jalur tambahan adalah klasifikasi arah perubahan harga menggunakan dataset yang telah diseimbangkan. Pada eksperimen awal, performa model dapat dibandingkan antara kondisi sebelum balancing dan sesudah balancing untuk menilai dampak masing-masing metode terhadap kualitas prediksi kelas.

## 7. Kesimpulan Akhir Data Preparation
Secara keseluruhan, tahap Data Preparation berhasil menunjukkan bahwa strategi penanganan data perlu disesuaikan dengan karakter komoditas dan tujuan analisis. Simulasi missing value membuktikan bahwa metode imputasi terbaik berbeda antar komoditas, sedangkan simulasi class imbalance menegaskan pentingnya balancing ketika label arah digunakan. Dengan hasil ini, dataset telah siap dilanjutkan ke tahap modeling disertai dokumentasi output yang lengkap dan dapat ditelusuri.

## 8. Link Lampiran
- Link notebook/colab:
- Link repository github:

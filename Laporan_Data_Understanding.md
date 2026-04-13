# Laporan Final Data Understanding

## 1. Identitas Dataset
Dataset yang digunakan pada proyek ini adalah data Statistik Harga Pangan Harian Pasar Beringharjo dari portal resmi https://hargapangan.jogjakota.go.id/statistik. Data bersifat eksternal/public dan difokuskan pada empat komoditas, yaitu Bawang Merah, Cabai Rawit Hijau, Cabai Rawit Merah, dan Telur Ayam Ras. Cakupan waktu observasi berada pada rentang 2024-04-07 sampai 2026-04-07 sehingga cukup memadai untuk analisis deret waktu jangka pendek.

## 2. Data Collection
Proses pengumpulan data dilakukan dengan mengambil file CSV per komoditas dari portal resmi. Setiap file memiliki 731 baris dan 5 kolom utama, yaitu tanggal, komoditas, jumlah, satuan, dan harga_rp. Pada proses awal, data kemudian dibersihkan dan distandarkan tipe datanya agar siap dianalisis, khususnya pada kolom tanggal dan numerik.

## 3. Data Description
### 3.1 Struktur Umum
Hasil pemeriksaan struktur menunjukkan konsistensi antar file komoditas. Konsistensi ini memudahkan proses penggabungan data dan perbandingan antar komoditas pada tahap eksplorasi. Dari sisi kebutuhan modeling, fitur yang paling penting adalah tanggal sebagai basis urutan waktu, komoditas sebagai identitas seri, dan harga_rp sebagai target prediksi.

### 3.2 Statistik Utama
Secara statistik, Cabai Rawit Merah menunjukkan karakter paling volatil dibanding komoditas lain. Telur Ayam Ras cenderung lebih stabil pada sebaran tengah data. Perbedaan karakter ini penting karena menandakan bahwa strategi pemodelan kemungkinan tidak dapat disamaratakan untuk semua komoditas.

## 4. Data Exploration
### 4.1 Pola Waktu dan Sebaran
Eksplorasi visual melalui deret waktu menunjukkan perubahan harga harian yang cukup jelas pada seluruh komoditas. Pada boxplot, Cabai Rawit Merah memiliki rentang harga paling lebar sehingga dapat dikategorikan sebagai komoditas dengan dinamika harga paling agresif dalam data ini.

### 4.2 Korelasi Antar Komoditas
Analisis korelasi memperlihatkan hubungan paling kuat antara Cabai Rawit Hijau dan Cabai Rawit Merah, dengan nilai sekitar 0.75. Sebaliknya, Telur Ayam Ras memiliki keterkaitan yang relatif lebih lemah terhadap komoditas lain. Temuan ini mengindikasikan bahwa pergerakan harga antar komoditas tidak selalu saling mengikuti dengan kekuatan yang sama.

### 4.3 Insight Awal
Berdasarkan pola data yang terbentuk, fitur lag dan rolling statistic dinilai relevan untuk kebutuhan forecasting. Komoditas cabai memerlukan perhatian lebih dalam tahap modeling karena pergerakan harganya lebih tajam dan berpotensi menimbulkan error prediksi yang lebih tinggi.

## 5. Data Quality Assessment
Penilaian kualitas data menunjukkan bahwa data asli berada pada kondisi baik, ditandai dengan tidak adanya missing value dan duplikasi. Standarisasi format satuan berhasil diseragamkan ke kg sehingga perhitungan lintas komoditas tetap konsisten. Berdasarkan pendekatan IQR, outlier terdeteksi pada Bawang Merah sebanyak 14 data dan Telur Ayam Ras sebanyak 5 data, sementara dua komoditas cabai tidak menunjukkan outlier pada aturan yang sama.

## 6. Keterkaitan Dengan Business Understanding
Temuan pada tahap Data Understanding menguatkan kebutuhan bisnis yang telah dirumuskan pada tahap Business Understanding. Nilai volatilitas tertinggi terdapat pada Cabai Rawit Merah dengan CV 0.483, sehingga komoditas ini diperkirakan menjadi yang paling menantang saat diprediksi. Evaluasi baseline naive juga menunjukkan bahwa tingkat kesulitan prediksi tidak sama antar komoditas, sehingga pemilihan model perlu mempertimbangkan karakter masing-masing seri harga.

## 7. Kesimpulan DU
Secara keseluruhan, dataset dinilai layak dilanjutkan ke tahap Data Preparation. Kondisi data asli yang bersih memang mengurangi beban pembersihan data, namun simulasi penanganan masalah data tetap penting agar pipeline lebih siap menghadapi variasi kondisi pada implementasi nyata. Hasil tahap ini juga sudah cukup kuat untuk menjadi dasar rekayasa fitur dan perancangan eksperimen model pada tahap berikutnya.

## 8. Lampiran Output
Ringkasan hasil Data Understanding disimpan pada folder output dan digunakan sebagai lampiran pendukung laporan. File yang dihasilkan mencakup ringkasan deskriptif data, kualitas data, korelasi antar komoditas, statistik forecasting, baseline naive, serta bridge output yang menghubungkan DU dengan kebutuhan BU.

## 9. Link Lampiran
- Link notebook/colab: 
- Link repository github:

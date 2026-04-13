# Laporan Final Business Understanding

## 1. Latar Belakang
Perubahan harga pangan harian di Pasar Beringharjo memiliki dampak langsung terhadap aktivitas ekonomi lokal. Pedagang harus menentukan jumlah pembelian stok dalam kondisi harga yang dapat berubah cepat, konsumen perlu menyesuaikan pola belanja agar pengeluaran tetap efisien, dan pemerintah daerah membutuhkan informasi yang memadai untuk memantau stabilitas pasar. Dalam konteks tersebut, tim kami memilih pendekatan berbasis data agar proses pengambilan keputusan tidak hanya mengandalkan pengalaman lapangan, tetapi juga didukung oleh estimasi kuantitatif yang terukur.

## 2. Rumusan Masalah
Permasalahan utama pada proyek ini adalah belum tersedianya sistem prediksi harga harian per komoditas untuk horizon 1 sampai 7 hari di Pasar Beringharjo. Ketiadaan sistem ini membuat pihak terkait belum memiliki acuan prediktif yang konsisten untuk mendukung keputusan operasional jangka pendek.

## 3. Tujuan Bisnis
Tujuan bisnis proyek ini adalah menghasilkan prediksi harga harian per komoditas yang dapat digunakan secara praktis oleh stakeholder utama. Bagi pedagang, hasil prediksi diharapkan membantu perencanaan stok agar risiko kelebihan atau kekurangan barang dapat ditekan. Bagi konsumen, prediksi harga dapat menjadi referensi untuk menentukan waktu belanja yang lebih hemat. Bagi pemerintah daerah, keluaran proyek ini berfungsi sebagai sinyal awal untuk memantau gejolak harga dan menyiapkan langkah antisipatif.

## 4. Ruang Lingkup
### In Scope
Ruang lingkup proyek mencakup empat komoditas yang paling relevan dengan kebutuhan analisis tim, yaitu Bawang Merah, Cabai Rawit Hijau, Cabai Rawit Merah, dan Telur Ayam Ras. Prediksi difokuskan pada horizon jangka pendek, yaitu 1 hari dan 7 hari ke depan, dengan menggunakan data historis harian dari portal resmi harga pangan Kota Yogyakarta.

### Out of Scope
Hal-hal di luar cakupan pada tahap ini meliputi prediksi intraday, generalisasi ke pasar nasional, serta integrasi faktor eksternal yang lebih kompleks seperti cuaca, logistik, dan kebijakan. Batasan ini ditetapkan agar pengembangan awal tetap fokus dan dapat diselesaikan secara bertahap.

## 5. Stakeholder dan Nilai Manfaat
Stakeholder utama dalam proyek ini terdiri dari pedagang, konsumen, dan pemerintah daerah. Pedagang memperoleh manfaat dalam bentuk dasar kuantitatif untuk strategi pembelian barang dan pengelolaan stok. Konsumen memperoleh manfaat berupa referensi waktu belanja yang lebih rasional. Pemerintah daerah memperoleh dukungan informasi untuk memperkuat aktivitas monitoring harga dan antisipasi perubahan pasar.

## 6. Asumsi dan Batasan
### Asumsi
Proyek ini dibangun di atas asumsi bahwa pola historis harga harian cukup representatif untuk memodelkan pergerakan harga jangka pendek. Selain itu, data dari portal resmi diasumsikan memiliki kualitas yang memadai untuk membentuk baseline awal dan eksperimen lanjutan.

### Batasan
Batasan utama proyek adalah keterbatasan fitur pada tahap awal yang masih berfokus pada atribut inti dataset. Di sisi lain, peristiwa khusus yang bersifat ekstrem atau tidak rutin berpotensi menurunkan performa model karena tidak seluruh dinamika eksternal tercakup pada fase awal pengembangan.

## 7. Kriteria Keberhasilan
### Keberhasilan Bisnis
Keberhasilan bisnis ditandai ketika hasil prediksi dapat dipahami oleh stakeholder non-teknis dan mampu membantu keputusan operasional sederhana di tingkat harian.

### Keberhasilan Teknis
Keberhasilan teknis ditandai dengan tersedianya baseline sebagai acuan minimum evaluasi. Model yang dikembangkan pada tahap berikutnya harus menunjukkan perbaikan dibanding baseline berdasarkan metrik MAE, RMSE, dan MAPE agar peningkatan performa dapat dibuktikan secara objektif.

## 8. Risiko Proyek
Risiko utama proyek terletak pada tingginya volatilitas beberapa komoditas, khususnya kelompok cabai, yang dapat meningkatkan error prediksi. Selain itu, periode musiman atau peristiwa khusus berpotensi menyebabkan pergeseran pola sehingga model historis perlu dievaluasi secara berkala.

## 9. Output yang Diharapkan
Output yang diharapkan dari tahap Business Understanding adalah dokumen acuan yang menjelaskan arah proyek, kebutuhan bisnis, serta indikator keberhasilan yang terukur. Dokumen ini berfungsi sebagai penghubung ke tahap Data Understanding dan Data Preparation, sekaligus menjadi dasar justifikasi pemilihan fitur dan pendekatan model pada tahap modeling.

## 10. Tindak Lanjut
Tindak lanjut proyek dilakukan secara bertahap dengan menuntaskan Data Understanding untuk memverifikasi karakter data aktual, dilanjutkan Data Preparation untuk menguji penanganan masalah data melalui simulasi missing value dan class imbalance. Setelah itu, eksperimen model deret waktu disusun dan dibandingkan dengan baseline naive agar kualitas model dapat dinilai secara sistematis.

## 11. Link Lampiran
- Link notebook/colab:
- Link repository github:

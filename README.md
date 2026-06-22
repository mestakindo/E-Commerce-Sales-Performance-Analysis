# E-Commerce Sales Performance Analysis

## 📌 1. Asal-Usul Data (Data Origin)
Dataset yang digunakan dalam proyek ini adalah **"Online Retail Dataset"** yang diperoleh dari **UCI Machine Learning Repository**. 
* **Konteks Data:** Ini merupakan data transaksi riil (bukan simulasi) dari sebuah perusahaan ritel online resmi yang berbasis di **United Kingdom (UK)**.
* **Rentang Waktu:** Data mencatat seluruh transaksi selama 1 tahun, mulai dari **1 Desember 2010 hingga 9 Desember 2011**.
* **Karakteristik Bisnis:** Toko ini berfokus menjual barang-barang hadiah unik (*unique all-occasion gifts*). Mayoritas pelanggan dari toko ini adalah pedagang grosir (*wholesalers/resellers*), sehingga volume barang per transaksi cenderung besar.

---

## ⚙️ 2. Deskripsi Karakteristik & Keanehan Data (Data Assessment)
Di dunia nyata, tidak ada data yang 100% bersih. Saat pertama kali diinspeksi, dataset ini memiliki beberapa masalah yang mencerminkan kondisi riil di lapangan:
* **Missing Values pada `CustomerID` (135.080 baris):** Terjadi karena toko menyediakan fitur *Guest Checkout* (pembelian tanpa mendaftar akun). Akibatnya, sistem tidak merekam ID Pelanggan.
* **Missing Values pada `Description` (1.454 baris):** Disebabkan oleh *human error* (admin lupa menginput nama produk saat mendaftarkan kode stok baru) atau gangguan sinkronisasi sistem (*system glitch*).
* **Data Duplikat (5.268 baris):** Terjadi akibat kendala jaringan atau perilaku pengguna yang menekan tombol *"Submit Order"* secara berulang-ulang saat transaksi sedang diproses.

---

## 🧼 3. Masalah Pembersihan Data & Solusinya (Data Cleaning)
Untuk menjaga akurasi hitungan performa bisnis, dilakukan proses pembersihan terhadap dua masalah teknis utama:
1. **Anomali Nilai Negatif (`Quantity` & `UnitPrice` < 0):** Nilai minus pada jumlah barang mengindikasikan adanya **transaksi retur (pengembalian barang) atau pembatalan**. Karena tujuan proyek ini adalah menghitung **pendapatan murni (uang masuk)**, data retur ini disaring dan dikeluarkan. Kita hanya mempertahankan transaksi sukses (`Quantity > 0` dan `UnitPrice > 0`).
2. **Kesalahan Tipe Data Waktu (`InvoiceDate`):** Di awal, Python membaca kolom tanggal sebagai teks biasa (*object*), sehingga tidak bisa diurutkan secara kronologis. Solusinya, tipe data diubah menjadi *datetime* agar analisis tren berbasis waktu (*time-series*) bisa dilakukan secara akurat.

---

## ❓ 4. Pertanyaan Bisnis & Alasan Pemilihannya (Business Justification)
Proyek ini mengunci 3 pertanyaan utama yang menjadi metrik kompas (*North Star Metrics*) bagi jajaran manajemen perusahaan e-commerce:

1. **Bagaimana tren penjualan (Revenue) dan jumlah order dari bulan ke bulan? Apakah ada pola musiman (seasonality)?**
   * *Alasan:* Perusahaan perlu memetakan bulan-bulan puncak (*peak season*) dan bulan sepi agar tim operasional bisa mempersiapkan stok barang dan tim marketing bisa mencuri *start* kampanye promosi.
2. **Wilayah (Country) mana yang menghasilkan kontribusi penjualan tertinggi?**
   * *Alasan:* Manajemen harus tahu di mana dominasi pasar mereka berada, mengukur risiko ketergantungan pada satu wilayah, serta melihat peluang ekspansi ke pasar yang masih sepi.
3. **Bagaimana pergeseran rata-rata nilai transaksi pelanggan (Average Order Value - AOV) dari bulan ke bulan?**
   * *Alasan:* Untuk memahami perilaku belanja, apakah pertumbuhan pendapatan didorong karena pelanggan makin sering belanja (frekuensi), atau karena mereka sekali belanja langsung memborong banyak (nominal keranjang belanja).

---

## 📊 5. Temuan Kunci (Key Insights)
1. **Puncak Musiman:** Penjualan dan jumlah order meroket tajam dan mencapai puncaknya pada **November 2011**, dipicu oleh persiapan belanja libur akhir tahun (*Black Friday* & Natal). Penurunan drastis pada Desember 2011 hanya berupa anomali semu karena keterbatasan data (pencatatan terpotong hanya sampai tanggal 9 Desember).
2. **Konsentrasi Pasar Tinggi:** Pasar didominasi mutlak oleh **United Kingdom (UK) dengan kontribusi lebih dari 90%** total pendapatan. Bisnis ini memiliki risiko tinggi jika terjadi isu makroekonomi di UK.
3. **Lonjakan AOV Akhir Tahun:** Meskipun volume transaksi di Desember 2011 sedikit (karena data terpotong), nilai **AOV mencapai titik tertinggi**. Ini membuktikan perilaku penonton menjelang Natal yang cenderung melakukan *last-minute premium shopping* (belanja borongan dengan nominal besar).

---

## 💡 6. Rekomendasi Bisnis (Actionable Insights)
* **Pemasaran Proaktif Akhir Tahun:** Memulai kampanye promosi musiman sejak September-Oktober untuk mengunci perhatian pelanggan sebelum lonjakan besar di bulan November.
* **Diversifikasi Wilayah:** Melakukan ekspansi pasar secara bertahap melalui pemasaran digital terarget ke negara tetangga potensial terdekat (seperti Jerman atau Prancis) untuk membagi risiko ketergantungan pasar UK.
* **Strategi Bundling Premium:** Memanfaatkan tingginya AOV di bulan Desember dengan meluncurkan paket *bundling* produk premium atau program "Minimal Belanja untuk Gratis Ongkir" demi mendorong nilai transaksi per keranjang belanja menjadi lebih tinggi lagi.

---

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** Pandas, Matplotlib, Seaborn
* **Tool:** Jupyter Notebook

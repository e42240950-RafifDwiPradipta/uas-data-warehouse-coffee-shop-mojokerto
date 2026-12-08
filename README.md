# Coffee Shop Intelligence: Analisis Peta Persaingan & Strategi Bisnis Industri Kopi di Mojokerto Raya

Proyek Akhir (UAS) Mata Kuliah **Data Warehouse** — Program Studi Bisnis Digital, Politeknik Negeri Jember.

* **Penyusun:** Rafif Dwi Pradipta (`E42240950`)
* **Dosen Pengampu:** Eka Yuniar, S.Kom., MMSI
* **Video Presentasi & Demo:** [Tonton Presentasi di YouTube](https://youtu.be/0y44QBnwB4Y?si=F-9nbQ8Io6K8yCak)

---

## Latar Belakang & Masalah Bisnis
Pertumbuhan industri *coffee shop* di Mojokerto Raya membentang dari pusat urban (Kota Mojokerto & Mojosari) hingga kawasan wisata dataran tinggi (Trawas & Pacet). Tingginya tingkat persaingan menuntut pelaku usaha dan investor mengambil keputusan berbasis data (*data-driven*) untuk menjawab tiga pertanyaan utama:
1. **Lokasi:** Wilayah mana yang sudah jenuh (*Red Ocean*) dan mana yang potensial untuk ekspansi (*Blue Ocean*)?
2. **Harga & Format:** Segmen harga dan kategori usaha apa yang paling mendominasi pasar?
3. **Kualitas:** Bagaimana hubungan antara kepadatan gerai dengan tingkat kepuasan pelanggan (rating & ulasan)?

---

## Cakupan Dataset & Arsitektur Data Warehouse
Dataset diperoleh melalui *web scraping* platform Google Maps (Desember 2026) yang mencakup **370 entitas coffee shop unik** dan **90.649 ulasan pelanggan** di empat wilayah utama Mojokerto Raya.

| Tahap Arsitektur | Tools | Proses Utama |
| :--- | :--- | :--- |
| **1. Extract** | Web Scraping (Google Maps) | Pengumpulan atribut nama gerai, kategori, rating, jumlah ulasan, rentang harga, dan alamat. |
| **2. Transform** | Excel Power Query | Penghapusan duplikasi, pembersihan format teks/angka, koreksi klasifikasi 4 wilayah, dan pengelompokan 3 segmen harga. |
| **3. Load & Modeling** | Excel Power Pivot (DAX) | Pemisahan *Fact Metrics* (Total Kafe, Rata-rata Rating, Dominasi Kedai Kopi, Total & Rata-rata Ulasan) dan *Dimensions* (Wilayah, Segmen Harga, Kategori Usaha). |

---

## Ringkasan Temuan Utama (Key Insights)
* **Paradoks Kuantitas vs Kualitas:** Kota Mojokerto memimpin populasi (**113 gerai**) sekaligus mencatat rating tertinggi (**4,59**), sedangkan kepadatan wisata di Trawas (**103 gerai**) memicu penurunan rating terendah (**4,48**) akibat lonjakan wisatawan akhir pekan.
* **Dominasi Format & Segmen Harga:** Format **Kedai Kopi** menguasai **78,6%** pasar (291 gerai; rating 4,56). Segmen harga **Ekonomis (`Rp 1–25 rb`)** mendominasi konsumsi harian (**38,4%**), diikuti segmen wisata **Menengah ke Atas (`> Rp 50 rb`)** sebesar **33,5%**.
* **Peluang Ekspansi (*Blue Ocean*):** Sebesar **58,4%** gerai terpusat di Kota Mojokerto dan Trawas. **Mojosari** (81 gerai; rating 4,56) dan **Pacet** (73 gerai; rating 4,54) menawarkan ruang ekspansi yang jauh lebih longgar dengan kualitas layanan stabil.
* **Konsentrasi Magnet Ulasan:** 10 gerai teratas menyumbang **36,7%** (33.244 ulasan) dari total ulasan Mojokerto Raya, dipimpin destinasi wisata alam seperti *Gartenhütte* (8.319 ulasan).

---

## Rekomendasi Strategi Bisnis
1. **Ekspansi Wilayah *Blue Ocean*:** Prioritaskan pembukaan gerai baru di **Mojosari** (pasar harian) atau **Pacet** (wisata alam) untuk menghindari kejenuhan di Kota Mojokerto.
2. **Penyesuaian Format & Harga:** Terapkan format Kedai Kopi Ekonomis (`Rp 1–25 rb`) untuk area urban, dan konsep *destination cafe* Menengah ke Atas (`> Rp 50 rb`) berbasis pemandangan alam untuk dataran tinggi.
3. **Perbaikan SOP di Trawas:** Pelaku usaha di Trawas perlu memperkuat manajemen antrean dan konsistensi produk pada jam sibuk akhir pekan.

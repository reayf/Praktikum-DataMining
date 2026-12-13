# Script Penjelasan: Scraping dan EDA Data Gizi

## Pembukaan

"Selamat pagi/siang. Saya Muhammad Rafie Safaraz Barus. Di tugas ini saya mengambil data gizi makanan dari situs nilaigizi.com, lalu mengolah dan menganalisisnya. Alurnya: scraping, deskripsi dataset, preprocessing, EDA, dan visualisasi."

## 1. Scraping

**Import:** "Saya pakai `requests` untuk mengambil halaman, `BeautifulSoup` untuk membaca HTML, `pandas` untuk mengolah tabel, serta `matplotlib` dan `seaborn` untuk grafik."

**Cek robots.txt:** "Alamat `robots.txt` membalas status 200, tetapi isinya halaman HTML biasa, bukan aturan robots. Artinya tidak ada larangan tertulis."

**Fungsi `scrape`:** "Fungsi ini mengambil satu halaman berdasarkan ID, yaitu nama, label sumber, persentase berat yang dapat dimakan, dan tabel gizinya. Kalau halamannya kosong, hasilnya `None`."

**Perulangan:** "Saya mengambil ID 1 sampai 1850 dengan jeda 0,5 detik, lalu menyimpan data mentah ke file JSONL. Kalau file sudah ada, scraping tidak diulang."

**Hasil:** "Dari 1850 halaman, 50 sudah dihapus dari situs, jadi ada 1800 data."

## 2. Deskripsi Dataset

"Fungsi `angka` mengambil angka dari teks, misalnya `8.40 g` menjadi 8,4. Fungsi `jenis_sumber` membagi makanan menjadi empat: bahan alami, buatan sendiri, produk industri (namanya mengandung PT, CV, UD, Tbk, atau Koperasi), dan merek/restoran."

"Datanya 1800 baris dan 40 kolom: 8 kolom informasi dan 32 zat gizi."

| Tipe atribut | Kolom |
|---|---|
| Nominal | id, nama, jenis_sumber, produsen, satuan_saji |
| Numerik diskrit | sajian_per_kemasan, bdd_persen |
| Numerik kontinu | takaran_saji dan zat gizi |
| Ordinal (turunan) | kategori_energi |

"Sumbernya terdiri dari bahan alami 65,8%, produk industri 20,3%, merek/restoran 11,7%, dan buatan sendiri 2,2%. Ada 185 produsen."

## 3. Preprocessing

**Per 100 g:** "Takaran saji tiap produk berbeda, jadi zat gizi utama saya ubah ke per 100 g. Kolom berhuruf besar, misalnya `Energi`, adalah nilai asli. Kolom huruf kecil, misalnya `energi`, sudah per 100 g. Untuk minuman, 1 ml saya anggap 1 g."

**Takaran nol:** "Ada 69 takaran saji bernilai 0, sebagian besar dari merek/restoran. Saya kosongkan."

**Natrium nol:** "Sekitar 84 sampai 89% produk mencatat natrium 0 mg, termasuk mi instan. Itu tidak masuk akal, jadi saya kosongkan. Median natrium berubah dari 2 menjadi 18 mg."

**Nilai mustahil:** "Ada 10 baris dengan energi di atas 910 kkal atau protein, lemak, dan karbohidrat di atas 105 g per 100 g. Energi tertingginya 6000 kkal. Nilai per 100 g-nya saya kosongkan."

**Duplikat dan kolom kosong:** "Tidak ada duplikat. Ada 11 kolom yang lebih dari 95% kosong, jadi saya hapus."

## 4. EDA

**Statistik deskriptif**

| Per 100 g | Rata-rata | Median | Maks |
|---|---|---|---|
| Energi (kkal) | 228,6 | 178,4 | 902 |
| Protein (g) | 9,1 | 5,4 | 80 |
| Lemak (g) | 9,0 | 3,1 | 100 |
| Karbohidrat (g) | 28,2 | 17,5 | 103,4 |
| Natrium (mg) | 184,7 | 18,0 | 11.998 |

"Semua skewness positif, artinya data condong ke kanan. Contohnya energi 0,77, lemak 2,95, dan natrium 10,5. Karena itu saya lebih melihat median."

**Nol kalori:** "Ada 23 item berenergi 0 kkal, misalnya air minum, teh tawar, dan pemanis."

**Kategori energi:** "Terbanyak kategori Sedang, 37%. Produk industri yang berkategori Tinggi 39,6%, sedangkan bahan alami 11,1%."

**Median energi per sumber:** "Produk industri 345, merek/restoran 298, bahan alami 144, dan buatan sendiri 134 kkal."

**Protein dan gula:** "Rasio protein per energi tertinggi dimiliki bahan hewani. Data jukku pallu kaloa perlu dicurigai, karena proteinnya 15,2 g tetapi energinya hanya 15 kkal. Ada 32 item dengan gula di atas 50 g, tertinggi Maxtea lemon tea 96 g."

**Outlier:** "Dengan metode IQR, outlier natrium 17%, lemak 7%, dan energi 0,6%. Nilai teratasnya wajar, seperti minyak, petis, terasi, dan whey protein, sehingga saya pertahankan."

**Cek Atwater:** "Saya memperkirakan energi dengan 4 kali protein, 9 kali lemak, 4 kali karbohidrat, dikurangi 2 kali serat. Kalau bedanya lebih dari 35% dari energi yang tercatat, saya anggap tidak konsisten. Hasilnya 47 baris, terbanyak pada data buatan sendiri, 17,9%."

## 5. Visualisasi

**Histogram:** "Energi punya dua puncak, sekitar 25 sampai 100 kkal dan sekitar 350 kkal, ditambah kelompok kecil di 900 kkal. Protein dan lemak sangat condong ke kanan."

**Boxplot:** "Median energi produk industri dan merek/restoran sekitar dua kali bahan alami. Outlier bahan alami adalah minyak dan lemak."

**Scatter plot:** "Garis hitam adalah energi dari lemak saja (9 kkal per gram) dan dari karbohidrat saja (4 kkal per gram). Hampir semua titik ada di atas garis, karena makanan juga punya zat lain."

**Heatmap:** "Saya pakai korelasi Spearman karena datanya condong dan ada outlier. Energi paling berkorelasi dengan lemak (0,73), lalu karbohidrat (0,60) dan protein (0,43)."

## Penutup

"Kesimpulannya, lemak paling erat hubungannya dengan energi, dan produk olahan lebih padat energi daripada bahan alami. Keterbatasannya, minuman dikonversi dengan asumsi, jenis sumber ditebak dari pola nama, dan produk yang diambil hanya ID 1 sampai 1850. Sekian, terima kasih."

## Kalau ditanya

**Kenapa outlier tidak dibuang?**
Nilai teratas yang saya periksa memang wajar, misalnya minyak dan terasi. Yang saya kosongkan hanya nilai yang mustahil. Tidak semua outlier saya periksa satu per satu.

**Kenapa batasnya 910 kkal dan 105 g?**
Lemak murni sekitar 900 kkal per 100 g. Total zat gizi dalam 100 g semestinya tidak lebih dari 100 g, ditambah toleransi.

**Kenapa serat dikurangi di rumus Atwater?**
Serat ikut terhitung dalam karbohidrat, padahal energinya hanya sekitar 2 kkal per gram.

**Kenapa toleransinya 35%?**
Itu batas yang saya tetapkan supaya selisih karena pembulatan tidak ikut terhitung.

**Kenapa data kosong tidak diisi?**
Karena yang kosong banyak, terutama gula. Kalau diisi, hasil analisisnya bisa menyesatkan.

**Apakah korelasi berarti sebab akibat?**
Tidak. Korelasi hanya menunjukkan dua nilai cenderung naik atau turun bersama.

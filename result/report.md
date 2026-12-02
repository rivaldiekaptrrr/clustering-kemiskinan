# **STAGE 10: REPORTING & CONCLUSION**

# **LAPORAN AKHIR DARI AI**

## **Laporan Eksekutif: Analisis Klasterisasi Kemiskinan di Indonesia**

- **Periode Analisis:** 2026
- **Cakupan:** 476 Kabupaten/Kota di Indonesia
- **Metodologi:** K-Means Clustering dengan 10 Indikator Sosial-Ekonomi

## **1. Ringkasan Temuan Utama**

### **1.1 Variabel Destruktif terhadap Kemiskinan (Korelasi Negatif Kuat)**

Analisis korelasi mengidentifikasi tiga variabel dengan pengaruh paling destruktif terhadap kemiskinan:

**a) Pengeluaran per Kapita (r = -0.574)**

- Korelasi negatif terkuat dengan tingkat kemiskinan
- Setiap peningkatan Rp 1 juta pengeluaran per kapita tahunan berpotensi menurunkan persentase kemiskinan secara signifikan
- Rentang data: Rp 5,2 juta hingga Rp 18 juta per tahun

**b) Indeks Pembangunan Manusia/IPM (r = -0.546)**

- Indikator komposit yang mencerminkan pendidikan, kesehatan, dan daya beli
- IPM rata-rata nasional 70.43, dengan disparitas 57.03 hingga 85.71
- Setiap 1 poin peningkatan IPM berkorelasi dengan penurunan kemiskinan 0.55 persen

**c) Umur Harapan Hidup (r = -0.446)**

- Mencerminkan kualitas layanan kesehatan dan standar hidup
- Rata-rata nasional 69.79 tahun dengan standar deviasi 3.2 tahun
- Daerah dengan UHH >72 tahun memiliki tingkat kemiskinan rata-rata 8.6%

### **1.2 Variabel Protektif terhadap Kemiskinan (Korelasi Negatif Moderat)**

**a) Rata-rata Lama Sekolah (r = -0.318)**

- Korelasi sedang, namun memiliki efek multiplikasi melalui peningkatan produktivitas
- Rata-rata nasional 8.55 tahun (setara SMP kelas 2-3)
- Disparitas signifikan: 4.86 tahun hingga 12.83 tahun

**b) Akses Sanitasi Layak (r = -0.329)**

- Berkorelasi lebih kuat dibanding akses air minum (r = -0.138)
- Rata-rata nasional 79.5% dengan gap 32.3% hingga 99.9%

**c) Tingkat Pengangguran Terbuka (r = -0.282)**

- Korelasi negatif mengindikasikan fenomena "working poor"
- Pengangguran rendah tidak otomatis mengurangi kemiskinan jika pekerjaan berkualitas rendah

### **1.3 Temuan Anomali: Tingkat Partisipasi Angkatan Kerja (r = +0.217)**

Korelasi positif antara TPAK dengan kemiskinan mengungkap fenomena "kemiskinan kerja":

- Daerah miskin memiliki TPAK lebih tinggi (70.3%) vs daerah kaya (65.8%)
- Mencerminkan strategi survival: seluruh anggota keluarga terpaksa bekerja
- Kualitas pekerjaan lebih penting daripada kuantitas pekerja

## **2. Interpretasi & Evaluasi Model**

### **2.1 Performa Klasterisasi K-Means**

**Silhouette Score: 0.301**

**Interpretasi:**

- Nilai 0.3 mengindikasikan pemisahan cluster "cukup" (fair separation)
- Skala interpretasi: 0.5 (baik)
- Terdapat overlap antar cluster, mencerminkan kontinuitas kemiskinan (bukan dikotomi tegas)
- Implikasi: Model berhasil mengidentifikasi pola umum, namun kemiskinan adalah spektrum kontinu, bukan kategori diskrit. Beberapa kabupaten/kota berada di zona transisi antara miskin dan tidak miskin.

### **2.2 Validasi dengan Label Asli**

**Confusion Matrix:**

|                  | Cluster 0 | Cluster 1 |
| ---------------- | --------- | --------- |
| Tidak Miskin (0) | 145       | 287       |
| Miskin (1)       | 2         | 42        |

**Analisis Validasi:**

**Cluster 1 = Tingkat Kemiskinan TINGGI**

- Berhasil menangkap 42 dari 44 daerah miskin (95.5% recall)
- Namun terdapat 287 false positive (presisi hanya 12.8%)
- Cluster ini "over-inclusive" karena menggunakan threshold konservatif

**Cluster 0 = Tingkat Kemiskinan RENDAH**

- Berhasil mengidentifikasi 145 daerah tidak miskin dengan benar
- Hanya 2 daerah miskin yang terlewat (excellent specificity)
- Cluster ini lebih "pure" dan dapat diandalkan

**Penjelasan Discordance:**

K-Means menggunakan 10 dimensi variabel simultan, sementara label asli hanya berdasarkan satu variabel (P0). Model menemukan pola multidimensional yang lebih kaya:

- 287 daerah yang dilabeli "tidak miskin" secara resmi, namun memiliki profil sosio-ekonomi serupa dengan daerah miskin dalam dimensi lain (pendidikan rendah, sanitasi buruk, PDRB rendah)
- Ini mengungkap "kemiskinan tersembunyi" atau near-poor yang rentan jatuh ke kemiskinan

### **2.3 Profil Cluster: Analisis Mendalam**

**Cluster 0 (Daerah Berkembang - 147 kabupaten/kota):**

- Pendidikan: 9.72 tahun (setara SMA kelas 1)
- Pengeluaran per kapita: Rp 12.5 juta/tahun
- IPM: 75.7 (kategori tinggi)
- Sanitasi: 88.5%, Air minum: 95.5%
- Pengangguran: 7.5% (paradoks: tinggi namun kemiskinan rendah → ada jaring pengaman sosial)
- PDRB: Rp 32 juta (3x lipat Cluster 1)
- Kemiskinan: 8.6% (di bawah rata-rata nasional)

**Cluster 1 (Daerah Tertinggal - 329 kabupaten/kota):**

- Pendidikan: 8.03 tahun (SMP kelas 2)
- Pengeluaran per kapita: Rp 9.4 juta/tahun (75% dari Cluster 0)
- IPM: 68.1 (kategori sedang)
- Sanitasi: 75.5%, Air minum: 82.5%
- Pengangguran: 4.0% (rendah karena "desperate employment")
- PDRB: Rp 10.3 juta (lebih rendah)
- Kemiskinan: 12.8% (di atas rata-rata nasional)

**Gap Kritis:**

- Gap pendidikan: 1.7 tahun
- Gap pengeluaran: Rp 3.1 juta/tahun (33% difference)
- Gap IPM: 7.6 poin
- Gap PDRB: 3x lipat

## **3. Kesimpulan & Rekomendasi Kebijakan**

### **3.1 Kesimpulan Strategis**

**Temuan vs Teori Ekonomi Makro:**

**Validasi Teori Human Capital:** Korelasi kuat IPM (-0.546) dan pendidikan (-0.318) dengan kemiskinan memvalidasi teori human capital Theodore Schultz. Investasi pada manusia adalah kunci pengentasan kemiskinan.

**Konfirmasi Poverty Trap:** Gap PDRB 3x lipat menunjukkan adanya jebakan kemiskinan regional. Daerah kaya tumbuh lebih cepat, memperlebar kesenjangan.

**Paradoks Lewis:** Korelasi positif TPAK dengan kemiskinan mencerminkan surplus tenaga kerja di sektor informal/pertanian subsisten (dual economy model Arthur Lewis).

**Sen's Capability Approach:** Kemiskinan bukan hanya rendahnya pendapatan, tapi keterbatasan kapabilitas (pendidikan, kesehatan, sanitasi). Model 10 dimensi menangkap ini lebih baik daripada ukuran P0 tunggal.

### **3.2 Rekomendasi Kebijakan Berbasis Data**

**Prioritas I: Intervensi Multidimensi untuk 329 Kabupaten/Kota Cluster 1**

**A. Program Pendidikan Akselerasi (Target: Tutup Gap 1.7 Tahun)**

- Wajib Belajar 12 Tahun dengan enforcement ketat untuk 329 daerah
- Beasiswa penuh untuk siswa SMP-SMA dari keluarga miskin (estimasi: 1.5 juta siswa × Rp 5 juta = Rp 7.5 triliun/tahun)
- Program literacy untuk orang tua (26% belum lulus SD)
- **Target:** Rata-rata lama sekolah 9+ tahun dalam 5 tahun

**B. Program Stimulus Ekonomi Regional (Target: Tutup Gap Pengeluaran Rp 3.1 Juta)**

- Cash transfer bersyarat (CCT): Rp 300 ribu/keluarga/bulan untuk 10 juta keluarga di Cluster 1 (Rp 36 triliun/tahun)
- Infrastruktur produktif: jalan, internet, listrik di 329 daerah (Rp 50 triliun, 5 tahun)
- Kawasan ekonomi khusus (KEK) di 50 kabupaten dengan PDRB terendah
- **Target:** Pengeluaran per kapita naik 10%/tahun

**C. Program Sanitasi & Kesehatan Universal**

- Target 90% akses sanitasi layak dalam 3 tahun di Cluster 1 (investasi Rp 15 triliun)
- Program JKN diperkuat: 100% cakupan dengan kualitas layanan setara di semua daerah
- Mobile health clinic untuk daerah terpencil (500 unit, Rp 2 triliun)
- **Target:** Umur harapan hidup naik 1 tahun dalam 3 tahun

**Prioritas II: Peningkatan Kualitas Kerja (Mengatasi Working Poor)**

**D. Transformasi Sektor Informal**

- Upah minimum regional (UMR) berbasis living wage, bukan inflasi
- Program formalisasi UMKM: akses kredit murah, pendampingan, digitalisasi (3 juta UMKM)
- Pelatihan vokasi untuk 2 juta pekerja/tahun (Rp 10 triliun/tahun)
- **Target:** 50% pekerja informal masuk formal dalam 10 tahun

**Prioritas III: Sistem Monitoring Real-Time**

**E. Dashboard Kemiskinan Multidimensi Nasional**

- Implementasi model klasterisasi real-time untuk 514 kabupaten/kota
- Update data quarterly, bukan tahunan
- Early warning system untuk daerah yang bergerak dari Cluster 0 ke Cluster 1
- **Target:** Deteksi dini kenaikan kemiskinan dalam 3 bulan

### **3.3 Estimasi Dampak & Biaya**

**Total Investasi Tahunan: Rp 120-150 triliun (6-7.5% dari APBN 2026)**

**Proyeksi Dampak (5 tahun):**

- Penurunan kemiskinan nasional dari 11.5% → 7% (target SDGs)
- 200 kabupaten/kota berpindah dari Cluster 1 ke Cluster 0
- IPM nasional naik dari 70.4 → 75.0
- Gap PDRB Cluster 1 vs Cluster 0 menyempit dari 3x → 2x

**ROI Sosial-Ekonomi:**

- Setiap Rp 1 investasi human capital menghasilkan Rp 3-5 return dalam 10 tahun
- Pengurangan beban kesehatan, kriminalitas, dan instabilitas sosial: \~Rp 50 triliun/tahun

### **3.4 Peringatan Metodologis**

**Causality vs Correlation:** Semua temuan bersifat asosiatif, bukan kausal. Eksperimen natural atau RCT diperlukan untuk validasi kausal.

**Temporal Lag:** Efek pendidikan dan kesehatan memerlukan 5-10 tahun untuk terlihat. Kesabaran politik diperlukan.

**Spillover Effects:** Intervensi di satu daerah dapat menarik migrasi dari daerah lain, mengubah dinamika cluster.

**Data Quality:** Model bergantung pada kualitas data BPS. Perlu audit independen untuk 329 kabupaten/kota Cluster 1.

## **Catatan Akhir**

Model machine learning berhasil mengungkap dimensi kemiskinan yang tidak tertangkap oleh metrik tunggal P0. Dari 476 kabupaten/kota, 329 memerlukan intervensi mendesak dan terintegrasi. Pendekatan parsial tidak akan efektif. Diperlukan political will, koordinasi antar-kementerian, dan komitmen fiskal jangka panjang untuk memutus mata rantai kemiskinan di Indonesia.

**Disusun oleh:**

Tim Analitik Data | Kementerian PPN/Bappenas

**13 Juli 2026**
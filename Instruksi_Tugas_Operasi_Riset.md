<!-- Halaman 1 -->

MATA KULIAH OPERASI RISET

           INSTRUKSI TUGAS
           OPERASI RISET

                   Analisis dan Optimasi Sistem Berdasarkan Studi Kasus


 Identitas Tugas                                    Keterangan
 Mata Kuliah                                            Operasi Riset
                                                             Studi kasus dan analisis kuantitatif (Case-Based
 Bentuk Tugas
                                                       Assignment)
 Metode Pembelajaran                                Case-Based Learning
 Materi                                                      Teori Antrian, Shortest Path, dan Maximum Flow
 Bentuk Pengerjaan                                  Kelompok
 Luaran                                                 Laporan, file perhitungan, dan presentasi


A. Tujuan Pembelajaran

Setelah menyelesaikan tugas ini, mahasiswa diharapkan mampu:

1.  Mengidentifikasi dan menganalisis permasalahan operasional dalam suatu sistem nyata.
2.  Memformulasikan permasalahan menggunakan model matematika Operasi Riset.
3.  Menerapkan teori antrian untuk mengevaluasi efisiensi pelayanan.
4.  Menentukan jalur terpendek (Shortest Path) dalam suatu jaringan.
5.  Menentukan kapasitas aliran maksimum (Maximum Flow) dalam suatu jaringan.
6.  Menginterpretasikan hasil perhitungan dan memberikan rekomendasi keputusan berdasarkan hasil
    analisis.

B. Studi Kasus Utama

Optimalisasi Operasional Pusat Distribusi dan Logistik

Sebuah perusahaan distribusi memiliki pusat distribusi yang melayani penerimaan barang, penyimpanan,
pemrosesan pesanan, dan pengiriman barang ke berbagai wilayah. Dalam menjalankan operasionalnya,
perusahaan menghadapi tiga permasalahan utama:
  Permasalahan antrean pelayanan: terjadi penumpukan kendaraan pengiriman pada area penerimaan dan
   pemeriksaan barang sehingga meningkatkan waktu tunggu dan menurunkan efisiensi operasional.
  Permasalahan jalur distribusi: perusahaan harus menentukan rute pengiriman paling efisien dari pusat
     distribusi menuju beberapa lokasi tujuan dengan mempertimbangkan jarak atau waktu tempuh.
  Permasalahan kapasitas distribusi: perusahaan perlu mengetahui kapasitas maksimum barang yang
    dapat dialirkan melalui jaringan distribusi dari gudang utama menuju pusat distribusi regional dengan
   mempertimbangkan keterbatasan kapasitas setiap jalur.
Berdasarkan permasalahan tersebut, mahasiswa diminta menyelesaikan tiga analisis menggunakan metode
Operasi Riset berikut.

C. Soal dan Instruksi Pengerjaan

1. Teori Antrian (Queueing Theory)

Studi kasus: Antrean Kendaraan di Pusat Distribusi

Perusahaan mengalami antrean kendaraan yang akan melakukan pemeriksaan dan penerimaan barang.
Kondisi operasional diketahui sebagai berikut:

                                                          Instruksi Tugas Operasi Riset

---

<!-- Halaman 2 -->

MATA KULIAH OPERASI RISET
   Rata-rata kedatangan kendaraan (λ) = 12 kendaraan per jam.
   Rata-rata pelayanan (μ) = 15 kendaraan per jam.
  Jumlah fasilitas pelayanan (server) = 1.
  Kedatangan diasumsikan mengikuti proses Poisson dan waktu pelayanan mengikuti distribusi
    eksponensial.
Pertanyaan:

7.  Identifikasi karakteristik sistem antrean berdasarkan studi kasus tersebut.
8.  Tentukan model antrean yang sesuai dan jelaskan alasannya.
9.  Hitung indikator kinerja sistem antrean: tingkat utilisasi fasilitas pelayanan (ρ), probabilitas tidak terdapat
   kendaraan dalam sistem (P  ), rata-rata jumlah kendaraan dalam antrean (Lq), rata-rata jumlah kendaraan
   dalam sistem (Ls), rata-rata waktu tunggu dalam antrean (Wq), dan rata-rata waktu kendaraan berada
   dalam sistem (Ws).
10. Analisis apakah fasilitas pelayanan saat ini sudah cukup efektif.
11. Jika perusahaan menambahkan satu fasilitas pelayanan lagi dengan kapasitas pelayanan yang sama,
   bagaimana perubahan kinerja sistem antrean? Bandingkan hasilnya menggunakan model M/M/2.
12. Berikan rekomendasi jumlah fasilitas pelayanan yang sebaiknya digunakan perusahaan berdasarkan hasil
    analisis.

2. Shortest Path

Studi kasus: Penentuan Rute Pengiriman Terpendek

Perusahaan memiliki satu gudang utama yang harus mengirimkan barang ke pusat distribusi regional. Angka
pada setiap jalur menunjukkan jarak tempuh dalam kilometer.

 Jalur                                               Jarak (km)
 A – B                                             4
 A – C                                            2
 B – C                                            1
 B – D                                            5
 C – D                                            8
 C – E                                            10
 D – E                                            2
 D – F                                             6
 E – F                                             3
 B – E                                             7

Keterangan: A = Gudang Utama; B, C, D, dan E = titik transit distribusi; F = Pusat Distribusi Regional. Seluruh
jalur diasumsikan dapat dilalui dua arah.

Pertanyaan:

13. Gambarkan jaringan distribusi berdasarkan data yang diberikan.
14. Identifikasi simpul (node), sisi (edge), dan bobot (weight) dalam jaringan tersebut.
15. Tentukan jalur terpendek dari Gudang Utama (A) menuju Pusat Distribusi Regional (F).
16. Gunakan algoritma Dijkstra untuk memperoleh jalur terpendek tersebut.
17. Tampilkan proses iterasi perhitungan algoritma Dijkstra secara sistematis dalam bentuk tabel.
18. Hitung total jarak yang harus ditempuh melalui jalur terpendek.
19. Bandingkan hasil optimasi dengan rute alternatif yang dipilih sebagai pembanding. Jelaskan dasar
    pemilihan rute pembanding.
20. Berikan rekomendasi rute pengiriman yang paling efisien berdasarkan hasil perhitungan.

3. Maximum Flow (Aliran Maksimum)

Studi kasus: Optimalisasi Kapasitas Aliran Distribusi Barang

Perusahaan ingin mengetahui jumlah maksimum barang yang dapat dikirim dari gudang utama menuju pusat
distribusi regional melalui jaringan distribusi. Kapasitas maksimum setiap jalur adalah sebagai berikut:

 Jalur                                               Kapasitas (unit/hari)

                                                          Instruksi Tugas Operasi Riset

---

<!-- Halaman 3 -->

MATA KULIAH OPERASI RISET

 S – A                                             10
 S – B                                             8
 A – B                                             5
 A – C                                            7
 B – C                                            3
 B – D                                            9
 C – D                                            4
 C – T                                             8
 D – T                                             12

Keterangan: S = Source (Gudang Utama); A, B, C, dan D = titik distribusi antara; T = Sink (Pusat Distribusi
Regional).

Pertanyaan:

21. Gambarkan jaringan aliran distribusi berdasarkan data kapasitas yang diberikan.
22. Identifikasi source, sink, intermediate nodes, dan kapasitas setiap jalur.
23. Tentukan nilai aliran maksimum (Maximum Flow) dari S menuju T.
24. Gunakan algoritma Ford-Fulkerson atau Edmonds-Karp untuk menyelesaikan permasalahan tersebut.
25. Tampilkan proses pencarian jalur augmentasi (augmenting path) dan nilai aliran tambahan pada setiap
     iterasi.
26. Buat tabel yang menunjukkan kapasitas awal, aliran yang digunakan, dan kapasitas residual setiap jalur.
27. Tentukan total kapasitas aliran maksimum yang dapat dikirimkan perusahaan dalam satu hari.
28. Identifikasi jalur atau kapasitas yang menjadi hambatan (bottleneck) dalam jaringan distribusi.
29. Berikan rekomendasi kepada perusahaan untuk meningkatkan kapasitas distribusi berdasarkan hasil
    analisis.

D. Ketentuan Pengerjaan

30. Tugas dikerjakan secara berkelompok.
31. Setiap kelompok wajib menyelesaikan ketiga studi kasus.
32. Setiap jawaban harus disertai identifikasi permasalahan, model matematika, rumus dan tahapan
    perhitungan, hasil perhitungan, interpretasi hasil, serta rekomendasi keputusan.
33. Mahasiswa diperbolehkan menggunakan Microsoft Excel, R, Python, atau perangkat lunak lain untuk
   membantu proses perhitungan.
34. Penggunaan perangkat lunak tidak menggantikan kewajiban menjelaskan proses matematis dan algoritma
   yang digunakan.
35. Setiap grafik, tabel, jaringan, dan visualisasi harus diberi judul serta keterangan.
36. Mahasiswa wajib mencantumkan referensi apabila menggunakan sumber tambahan.
37. Setiap anggota kelompok harus memahami keseluruhan proses penyelesaian tugas.

E. Format Laporan

 Bagian                                                                Isi
 Cover                                                   Judul tugas, nama anggota, NIM, dan mata kuliah
 BAB I                                              Pendahuluan dan identifikasi masalah
 BAB II                                            Landasan teori Operasi Riset
 BAB III                                                Penyelesaian Studi Kasus 1: Teori Antrian
 BAB IV                                                Penyelesaian Studi Kasus 2: Shortest Path
 BAB V                                                Penyelesaian Studi Kasus 3: Maximum Flow
 BAB VI                                              Kesimpulan dan rekomendasi
 Daftar Pustaka                                           Referensi yang digunakan
 Lampiran                                                 Perhitungan, kode program, dan hasil simulasi


F. Rubrik Penilaian

 Komponen Penilaian                              Bobot

                                                          Instruksi Tugas Operasi Riset

---

<!-- Halaman 4 -->

MATA KULIAH OPERASI RISET

  Identifikasi dan pemodelan masalah                 15%
 Ketepatan rumus dan metode matematis              20%
 Proses perhitungan dan algoritma                  25%
 Interpretasi hasil analisis                        15%
 Rekomendasi keputusan                        10%
 Kualitas laporan dan visualisasi                    10%
 Presentasi dan penguasaan materi                5%
 TOTAL                                      100%


G. Output yang Dikumpulkan

38. Laporan tugas dalam format PDF atau DOCX.
39. File perhitungan dalam format Excel, R, Python, atau perangkat lunak lainnya.
40. Slide presentasi yang memuat ringkasan studi kasus, metode, hasil, dan rekomendasi.

H. Pertanyaan Reflektif

41. Mengapa teori antrian penting dalam pengambilan keputusan operasional perusahaan?
42. Bagaimana algoritma Shortest Path dapat membantu perusahaan mengurangi biaya distribusi?
43. Apa perbedaan tujuan optimasi Shortest Path dan Maximum Flow?
44. Apakah jalur terpendek selalu menghasilkan kapasitas distribusi maksimum? Jelaskan.
45. Bagaimana ketiga metode Operasi Riset tersebut dapat diintegrasikan untuk meningkatkan efisiensi
    operasional perusahaan?

Pesan untuk Mahasiswa

  Tugas ini bukan sekadar menyelesaikan soal matematis. Mahasiswa diharapkan mampu berpikir
   analitis, membangun model kuantitatif, menginterpretasikan hasil, dan menerjemahkan hasil
   perhitungan menjadi rekomendasi keputusan yang dapat diterapkan dalam permasalahan nyata.

Catatan Akademik

Ketiga studi kasus menggunakan konteks perusahaan distribusi yang saling melengkapi, tetapi model
matematisnya dianalisis secara terpisah. Mahasiswa dapat membandingkan penyelesaian manual dengan
hasil komputasi menggunakan R, Python, atau Microsoft Excel. Seluruh asumsi yang digunakan dalam
analisis harus dinyatakan secara jelas.





                                                          Instruksi Tugas Operasi Riset

---

<!-- Halaman 5 -->

MATA KULIAH OPERASI RISET

I. Ketentuan Analisis Mandiri dan Penggunaan AI

Tugas ini dirancang untuk menilai kemampuan mahasiswa dalam mengumpulkan bukti, membangun
model, melakukan perhitungan, dan mempertanggungjawabkan keputusan. Jawaban yang hanya
berupa rangkuman teori atau hasil generik dari AI tidak memenuhi persyaratan tugas.

1. Data dan bukti yang wajib dibuat oleh kelompok

46. Setiap kelompok wajib melakukan pengamatan atau pengumpulan data sederhana secara langsung. Data
    tidak boleh seluruhnya diambil dari contoh internet atau dihasilkan oleh AI.
47. Lampirkan bukti proses pengumpulan data, misalnya foto situasi tanpa menampilkan wajah atau data
    pribadi, catatan observasi bertanggal, tangkapan layar peta/rute, lembar pencatatan, atau dokumentasi
    pengukuran.
48. Cantumkan lokasi atau objek pengamatan, tanggal dan waktu, metode pengumpulan, jumlah data, satuan,
    serta asumsi yang digunakan. Jika data tidak dapat diperoleh secara langsung, kelompok harus
    menjelaskan alasan dan menggunakan data sekunder yang dapat diverifikasi.
49. Data mentah wajib dilampirkan. Jangan hanya menyerahkan tabel hasil akhir. Identitas pribadi, nomor
    telepon, pelat kendaraan, dan informasi sensitif lainnya tidak boleh dicantumkan.

2. Tugas lapangan/validasi untuk setiap materi

 Materi                                 Aktivitas wajib                      Bukti yang diserahkan

                                     Amati satu layanan nyata yang
                                          memiliki antrean, misalnya kantin,
                                            loket administrasi, kasir, atau layanan   Tabel data mentah dengan waktu
                                   kampus. Catat sekurang-kurangnya    kedatangan dan pelayanan;
 Teori Antrian                      30 kejadian kedatangan dan waktu     dokumentasi lokasi; perbandingan
                                          mulai/selesai pelayanan. Jika kondisi    hasil pengamatan dengan model
                                            tidak memungkinkan, gunakan jumlah  M/M/1 atau M/M/2.
                                       observasi yang disetujui dosen dan
                                         jelaskan keterbatasannya.
                                    Tentukan minimal 5 titik lokasi yang
                                        relevan di lingkungan kampus atau     Sketsa jaringan buatan kelompok;
                                     area yang disetujui dosen. Ukur atau    sumber/pengukuran jarak; tabel bobot
 Shortest Path
                                                verifikasi jarak antarlokasi yang dapat    sisi; tabel iterasi Dijkstra; tangkapan
                                                     dilalui. Bangun jaringan sendiri dan      layar peta sebagai verifikasi.
                                         hitung rute dari titik asal ke tujuan.
                                 Bangun jaringan aliran yang masuk
                                         akal dari suatu objek, misalnya        Diagram jaringan berarah; tabel
                                               distribusi barang, aliran kendaraan,     sumber kapasitas dan alasan
                                        kapasitas koridor, atau proses         penetapannya; tabel augmenting
 Maximum Flow
                                        layanan. Tetapkan kapasitas setiap      path; perhitungan aliran dan
                                                    sisi berdasarkan hasil pengamatan,     kapasitas residual; identifikasi
                                             spesifikasi yang dapat ditelusuri, atau   bottleneck.
                                   asumsi teknik yang dijelaskan.


3. Variasi data antar kelompok

  Dosen dapat memberikan parameter awal yang berbeda kepada setiap kelompok, seperti tingkat
    kedatangan, tingkat pelayanan, jarak antarsimpul, atau kapasitas jalur.
   Setiap kelompok tetap wajib mengumpulkan atau memverifikasi data kontekstualnya sendiri. Kelompok
    tidak diperkenankan menyalin jaringan, tabel data mentah, atau hasil analisis kelompok lain.
   Jika dosen memberikan dataset dasar, kelompok harus melakukan satu skenario perubahan sendiri
    (what-if analysis), menjelaskan alasan perubahan, lalu membandingkan hasil sebelum dan sesudah
    perubahan.

4. Perhitungan manual dan verifikasi komputasi

                                                          Instruksi Tugas Operasi Riset

---

<!-- Halaman 6 -->

MATA KULIAH OPERASI RISET
50. Tampilkan sekurang-kurangnya satu contoh perhitungan manual yang lengkap untuk setiap metode,
   bukan hanya menampilkan hasil dari aplikasi.
51. Sertakan file Excel atau kode R/Python yang dapat dijalankan ulang. Beri komentar pada bagian penting
   kode dan jelaskan input, proses, serta output-nya.
52. Lakukan pemeriksaan silang antara perhitungan manual dan hasil perangkat lunak. Jika hasil berbeda,
    jelaskan penyebab dan cara memperbaikinya.
53. Mahasiswa harus dapat menjelaskan arti setiap parameter, asumsi model, satuan, dan interpretasi hasil.
    Output perangkat lunak tanpa penjelasan tidak memperoleh nilai penuh.

5. Penggunaan AI generatif

   AI boleh digunakan secara terbatas sebagai alat bantu untuk memahami konsep, memeriksa tata bahasa,
    mencari ide pengujian, atau membantu menemukan kesalahan kode.
   AI tidak boleh menggantikan observasi, pembuatan data, pemilihan asumsi, proses perhitungan yang
    harus dipahami, interpretasi, dan kesimpulan kelompok.
   Setiap penggunaan AI wajib dicantumkan pada bagian deklarasi penggunaan AI. Sebutkan nama alat,
    tujuan penggunaan, contoh prompt utama, bagian yang dibantu, serta langkah verifikasi yang dilakukan.
  Mahasiswa bertanggung jawab penuh atas keakuratan data, rumus, kode, sitasi, dan kesimpulan.
    Informasi atau referensi yang disarankan AI harus diperiksa kembali.
   Data observasi palsu, sumber fiktif, hasil perhitungan yang tidak dapat direproduksi, atau pengakuan
    sebagai hasil pengamatan padahal dibuat oleh AI dianggap sebagai pelanggaran integritas akademik.

J. Presentasi dan Uji Pemahaman Individu

Selain penilaian laporan kelompok, setiap anggota akan mengikuti sesi tanya jawab individu. Dosen dapat
memilih anggota secara acak dan meminta mahasiswa menjelaskan atau mengubah sebagian parameter
kasus.
   Menjelaskan alasan pemilihan model dan asumsi yang digunakan.
   Menelusuri satu langkah perhitungan secara langsung, misalnya menghitung Wq, memperbarui label pada
    algoritma Dijkstra, atau menentukan residual capacity.
   Menjelaskan mengapa jalur atau aliran tertentu dipilih dan apa arti hasilnya dalam konteks kasus.
  Menjawab pertanyaan perubahan kondisi, misalnya tingkat kedatangan meningkat, satu jalur ditutup, atau
    kapasitas salah satu sisi dikurangi.
  Menunjukkan data mentah, file perhitungan, atau bagian kode yang menjadi dasar jawaban.

K. Penyesuaian Rubrik Penilaian

 Komponen Penilaian                              Bobot

  Identifikasi masalah dan pemodelan                 10%
 Kualitas data, bukti observasi, dan validasi             15%
 Ketepatan rumus dan metode matematis              15%
 Perhitungan manual dan verifikasi komputasi           20%
 Interpretasi hasil dan rekomendasi                  10%
 Laporan, visualisasi, dan keterlacakan sumber          10%
 Presentasi dan uji pemahaman individu               20%
 TOTAL                                      100%


L. Deklarasi Penggunaan AI

Bagian ini wajib diisi dan dilampirkan pada akhir laporan, termasuk apabila kelompok tidak menggunakan AI.

 Pertanyaan                                    Jawaban kelompok

 Apakah kelompok menggunakan AI generatif? (Ya/Tidak)
 Nama alat AI yang digunakan (jika ada)


                                                          Instruksi Tugas Operasi Riset

---

<!-- Halaman 7 -->

MATA KULIAH OPERASI RISET

 Untuk keperluan apa AI digunakan?
 Contoh prompt atau instruksi utama yang digunakan
 Bagian jawaban/kode yang dibantu AI
 Bagaimana kelompok memeriksa kebenaran hasil
 bantuan AI?
                                                 Kami menyatakan bahwa data, perhitungan, analisis, dan
 Pernyataan tanggung jawab atas seluruh isi laporan        kesimpulan telah diperiksa dan dapat kami
                                                       pertanggungjawabkan.


Prinsip utama penilaian: yang dinilai bukan hanya jawaban akhir, tetapi juga bukti proses, kualitas
data, kemampuan menjelaskan metode, dan kemampuan setiap anggota mempertanggungjawabkan
hasil.





                                                          Instruksi Tugas Operasi Riset

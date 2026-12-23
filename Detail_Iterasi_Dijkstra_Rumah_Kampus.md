# Detail Iterasi Algoritma Dijkstra, Perhitungan Total Jarak, dan Perbandingan Rute

**Studi Kasus:** Perjalanan Sepeda Motor (Non-Tol) **Rumah (`R`) → Kampus (`K`)**  
**Graf Sederhana Titik Potong:** **34 node** (`R`, `P1`–`P32`, `K`) dan **51 busur berarah** (*super-edges*)  
**Referensi Visual:** [graf_skematis_dijkstra_manual.png](hasil_sp/graf_skematis_dijkstra_manual.png) dan [peta_titik_potong_bobot.png](hasil_sp/peta_titik_potong_bobot.png)

> **Catatan Presisi:** Seluruh proses relaksasi Dijkstra dihitung menggunakan **nilai presisi penuh dari sumber** (`tabel_edges_rute_alternatif.csv`, presisi 5 angka desimal km) tanpa pembulatan dini. Pembulatan hanya dilakukan pada tampilan ringkas akhir.

---

## 9. Tabel Iterasi Algoritma Dijkstra (Lengkap: Iterasi 0–34)

Seluruh **34 node** pada graf titik potong diproses satu per satu **tanpa ada iterasi yang dilewati**. Setiap baris menunjukkan node dengan jarak sementara minimum yang ditetapkan ke himpunan *permanent*, node pendahulu (*predecessor*), serta seluruh perubahan jarak hasil relaksasi busur keluar.

| Iterasi | Node Dipilih | Jarak Tetap (km) | Node Sebelumnya | Perubahan Jarak (Relaksasi) | Keterangan |
| :---: | :---: | :---: | :---: | :--- | :--- |
| 0 | **-** | - | - | Inisialisasi: d(R) = 0.000 km; semua node lain = ∞ | Kondisi awal sebelum node mana pun ditetapkan |
| 1 | **R** | 0.00000 | - | P10: ∞ → 0.10426 (via R, +0.10426); P9: ∞ → 0.13826 (via R, +0.13826) | Node asal ditetapkan |
| 2 | **P10** | 0.10426 | R | P11: ∞ → 1.08128 (via P10, +0.97702); P5: ∞ → 3.55899 (via P10, +3.45473); P8: ∞ → 0.63432 (via P10, +0.53006) | Jarak minimum sementara di luar himpunan tetap |
| 3 | **P9** | 0.13826 | R | Tidak ada perubahan | Jarak minimum sementara di luar himpunan tetap | Tidak ada jarak membaik (P11 (1.848 ≥ 1.081), P8 (0.787 ≥ 0.634)) |
| 4 | **P8** | 0.63432 | P10 | P7: ∞ → 0.74366 (via P8, +0.10934) | Jarak minimum sementara di luar himpunan tetap |
| 5 | **P7** | 0.74366 | P8 | P4: ∞ → 1.32083 (via P7, +0.57717) | Jarak minimum sementara di luar himpunan tetap |
| 6 | **P11** | 1.08128 | P10 | P14: ∞ → 1.26483 (via P11, +0.18355) | Jarak minimum sementara di luar himpunan tetap |
| 7 | **P14** | 1.26483 | P11 | P16: ∞ → 6.18134 (via P14, +4.91651); P19: ∞ → 7.94691 (via P14, +6.68208) | Jarak minimum sementara di luar himpunan tetap |
| 8 | **P4** | 1.32083 | P7 | P3: ∞ → 1.46650 (via P4, +0.14567) | Jarak minimum sementara di luar himpunan tetap |
| 9 | **P3** | 1.46650 | P4 | P1: ∞ → 2.87974 (via P3, +1.41324) | Jarak minimum sementara di luar himpunan tetap |
| 10 | **P1** | 2.87974 | P3 | P2: ∞ → 3.04982 (via P1, +0.17008) | Jarak minimum sementara di luar himpunan tetap |
| 11 | **P2** | 3.04982 | P1 | P15: ∞ → 11.27443 (via P2, +8.22461) | Jarak minimum sementara di luar himpunan tetap |
| 12 | **P5** | 3.55899 | P10 | P6: ∞ → 3.75755 (via P5, +0.19856) | Jarak minimum sementara di luar himpunan tetap |
| 13 | **P6** | 3.75755 | P5 | P12: ∞ → 5.37974 (via P6, +1.62219) | Jarak minimum sementara di luar himpunan tetap |
| 14 | **P12** | 5.37974 | P6 | P13: ∞ → 5.50801 (via P12, +0.12827) | Jarak minimum sementara di luar himpunan tetap |
| 15 | **P13** | 5.50801 | P12 | P15: 11.27443 → 8.47555 (via P13, +2.96754) | Jarak minimum sementara di luar himpunan tetap |
| 16 | **P16** | 6.18134 | P14 | P17: ∞ → 6.62705 (via P16, +0.44571) | Jarak minimum sementara di luar himpunan tetap |
| 17 | **P17** | 6.62705 | P16 | P25: ∞ → 11.22512 (via P17, +4.59807) | Jarak minimum sementara di luar himpunan tetap |
| 18 | **P19** | 7.94691 | P14 | P20: ∞ → 8.69752 (via P19, +0.75061) | Jarak minimum sementara di luar himpunan tetap |
| 19 | **P15** | 8.47555 | P13 | P18: ∞ → 10.22644 (via P15, +1.75089) | Jarak minimum sementara di luar himpunan tetap |
| 20 | **P20** | 8.69752 | P19 | P21: ∞ → 8.89417 (via P20, +0.19665) | Jarak minimum sementara di luar himpunan tetap |
| 21 | **P21** | 8.89417 | P20 | P23: ∞ → 9.73128 (via P21, +0.83711) | Jarak minimum sementara di luar himpunan tetap |
| 22 | **P23** | 9.73128 | P21 | P24: ∞ → 9.78966 (via P23, +0.05838) | Jarak minimum sementara di luar himpunan tetap |
| 23 | **P24** | 9.78966 | P23 | P27: ∞ → 12.18731 (via P24, +2.39765) | Jarak minimum sementara di luar himpunan tetap |
| 24 | **P18** | 10.22644 | P15 | P22: ∞ → 12.73085 (via P18, +2.50441) | Jarak minimum sementara di luar himpunan tetap |
| 25 | **P25** | 11.22512 | P17 | P26: ∞ → 11.71155 (via P25, +0.48643) | Jarak minimum sementara di luar himpunan tetap |
| 26 | **P26** | 11.71155 | P25 | P28: ∞ → 12.39646 (via P26, +0.68491) | Jarak minimum sementara di luar himpunan tetap |
| 27 | **P27** | 12.18731 | P24 | P31: ∞ → 15.02394 (via P27, +2.83663) | Jarak minimum sementara di luar himpunan tetap |
| 28 | **P28** | 12.39646 | P26 | P29: ∞ → 12.42305 (via P28, +0.02659) | Jarak minimum sementara di luar himpunan tetap |
| 29 | **P29** | 12.42305 | P28 | P30: ∞ → 12.78689 (via P29, +0.36384) | Jarak minimum sementara di luar himpunan tetap |
| 30 | **P22** | 12.73085 | P18 | Tidak ada perubahan | Jarak minimum sementara di luar himpunan tetap | Tidak ada tetangga baru untuk direlaksasi |
| 31 | **P30** | 12.78689 | P29 | P31: 15.02394 → 13.94870 (via P30, +1.16181); P32: ∞ → 14.62164 (via P30, +1.83475) | Jarak minimum sementara di luar himpunan tetap |
| 32 | **P31** | 13.94870 | P30 | P32: 14.62164 → 13.96379 (via P31, +0.01509) | Jarak minimum sementara di luar himpunan tetap |
| 33 | **P32** | 13.96379 | P31 | K: ∞ → 13.98583 (via P32, +0.02204) | Jarak minimum sementara di luar himpunan tetap |
| 34 | **K** | 13.98583 | P32 | Tidak ada perubahan | Node tujuan (Kampus) tercapai & ditetapkan | Tidak ada tetangga baru untuk direlaksasi |

> **Lampiran Status Lengkap 34 Node per Iterasi:** Matriks penuh nilai `(jarak, predecessor)` untuk **seluruh 34 node** di setiap iterasi `0–34` tersimpan rapi dalam file CSV agar tetap mudah dibaca dan diaudit: **[hasil_sp/tabel_iterasi_dijkstra_lengkap.csv](hasil_sp/tabel_iterasi_dijkstra_lengkap.csv)**.

### Rekonstruksi Rute dari *Predecessor* (Mundur dari `K` ke `R`)
* Penelusuran *predecessor*: `K` ← `P32` , `P32` ← `P31` , `P31` ← `P30` , `P30` ← `P29` , `P29` ← `P28` , `P28` ← `P26` , `P26` ← `P25` , `P25` ← `P17` , `P17` ← `P16` , `P16` ← `P14` , `P14` ← `P11` , `P11` ← `P10` , `P10` ← `R`
* **Rute terpendek hasil rekonstruksi:** **`R → P10 → P11 → P14 → P16 → P17 → P25 → P26 → P28 → P29 → P30 → P31 → P32 → K`**

---

## 10. Perhitungan Total Jarak Rute Terpendek

Rumus yang digunakan:
$$\text{Total Jarak} = \sum_{(u,v) \in P^*} w(u,v)$$

Berikut penjumlahan **presisi penuh** seluruh segmen pada jalur terpendek `P*` dari Rumah (`R`) ke Kampus (`K`):

| No | Ruas Node | Nama Ruas Jalan (OSM) | Jml Sub-Ruas OSM | Jarak Ruas (km) | Jarak Kumulatif (km) |
| :---: | :---: | :--- | :---: | :---: | :---: |
| 1 | `R → P10` | Tidak tersedia pada sumber | 2 | 0.10426 | 0.10426 |
| 2 | `P10 → P11` | Tidak tersedia pada sumber | 11 | 0.97702 | 1.08128 |
| 3 | `P11 → P14` | Tidak tersedia pada sumber | 1 | 0.18355 | 1.26483 |
| 4 | `P14 → P16` | Tidak tersedia pada sumber | 48 | 4.91651 | 6.18134 |
| 5 | `P16 → P17` | Tidak tersedia pada sumber | 8 | 0.44571 | 6.62705 |
| 6 | `P17 → P25` | Jalan H Nibon → Jalan Trembesi → Jalan Kapuk Timur → Jalan Kenari → Jalan Kenari Raya → Jalan Kenari | 22 | 4.59807 | 11.22512 |
| 7 | `P25 → P26` | Orange County Boulevard → Jalan Deltamas Boulevard | 4 | 0.48643 | 11.71155 |
| 8 | `P26 → P28` | Jalan Deltamas Boulevard | 2 | 0.68491 | 12.39646 |
| 9 | `P28 → P29` | Jalan Deltamas Boulevard | 1 | 0.02659 | 12.42305 |
| 10 | `P29 → P30` | Jalan Ganesha Boulevard | 1 | 0.36384 | 12.78689 |
| 11 | `P30 → P31` | Jalan Ganesha Boulevard | 6 | 1.16181 | 13.94870 |
| 12 | `P31 → P32` | Tidak tersedia pada sumber | 1 | 0.01509 | 13.96379 |
| 13 | `P32 → K` | Tidak tersedia pada sumber | 1 | 0.02204 | 13.98583 |
| — | **TOTAL** | **Rute Terpendek `OSM-R1`** | **108** | **13.98583 km** | **≈ 13.986 km** |

> **Pemeriksaan Silang:** Penjumlahan langsung dari file sumber ruas mentah (`tabel_edges_rute_alternatif.csv`) untuk `OSM-R1` adalah **`13.98583 km`**, **identik (selisih 0,00000 km)** dengan hasil penjumlahan pada graf titik potong 34 node (`13.98583 km`).

---

## 11. Perbandingan Alternatif Rute

### Tabel Perbandingan Rute

| Rute | Ringkasan Jalan | Total Jarak (km) | Estimasi Waktu | Selisih Jarak dari Terpendek | Sumber |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **OSM-R1** | Jalan H Nibon -> Jalan Trembesi -> Jalan Kapuk Timur -> Jalan Kenari -> Jalan Kenari Raya -> Jalan Kenari ... | 13.986 | Tidak tersedia (bobot jarak) | 0.000 km (Terpendek) | OpenStreetMap (Dijkstra) |
| **OSM-R2** | Jalan Permata 1 -> Jalan Irian -> Jalan Deltamas Boulevard, Cikarang -> Jalan Deltamas Boulevard | 15.827 | Tidak tersedia (bobot jarak) | +1.841 km (+13.2%) | OpenStreetMap (Dijkstra) |
| **OSM-R3** | Jalan Raya Cibarusah -> Jalan Pilar -> Jalan Karet 5 -> Jalan Karet Raya -> Jalan Karet 3 -> Jalan Ketapang ... | 16.855 | Tidak tersedia (bobot jarak) | +2.869 km (+20.5%) | OpenStreetMap (Dijkstra) |
| **OSM-R4** | Jalan Raya Cibarusah -> Jalan Sadar I -> Jalan Sadar II -> Jalan Anggrek 1 -> Jalan Anggrek 6 -> Jalan Al-Mukhlisin ... | 18.625 | Tidak tersedia (bobot jarak) | +4.639 km (+33.2%) | OpenStreetMap (Dijkstra) |
| **OSM-R5** | Jalan Dahliya Raya -> Jalan Cheri 2 -> Jalan Raya Cibarusah -> Jalan Al-Mukhlisin -> Jalan Raya Cibarusah -> Jalan Raya Industri ... | 21.699 | Tidak tersedia (bobot jarak) | +7.713 km (+55.1%) | OpenStreetMap (Dijkstra) |
| **OSRM-R1** | Jalan Raya Cibarusah -> Jalan Raya Industri -> Jalan Bekasi Raya -> Jalan Mohammad Husni Thamrin -> Jalan Raya Cibarusah -> Jalan Tol Jakarta–Cikampek ... | 22.845 | 28.2 menit | +8.859 km (+63.3%) | OSRM (Pembanding) |
| **OSRM-R2** | Jalan Raya Cibarusah -> Jalan Raya Industri -> Jalan Bekasi Raya -> Jalan Mohammad Husni Thamrin -> Jalan Raya Cibarusah -> Jalan Tol Jakarta–Cikampek ... | 23.950 | 28.5 menit | +9.964 km (+71.2%) | OSRM (Pembanding) |

### Dasar Pemilihan Rute Pembanding
1. **Alternatif Graf OSM (`OSM-R2` s.d. `OSM-R5`):** Dipilih menggunakan metode *Penalty-Based Diverse Dijkstra* (*loopless paths*) dengan batas tumpang-tindih panjang ruas $\le 72\%$. Tujuannya adalah menemukan **koridor perjalanan yang benar-benar berbeda**, bukan sekadar variasi belokan kecil di ruas yang sama.
2. **Alternatif Independen (`OSRM-R1` dan `OSRM-R2`):** Dipilih dari mesin *routing* publik **OSRM** (*Open Source Routing Machine*) yang meminimalkan **estimasi waktu tempuh kendaraan bermotor** (berdasarkan kelas jalan dan profil kecepatan), sehingga dapat dibandingkan langsung dengan Dijkstra yang meminimalkan **jarak fisik (km)**.
3. **Catatan Google Maps:** Akses otomatis Google Maps tidak tersedia tanpa *API Key* / *remote debugging* Chrome. Oleh karena itu, data Google Maps tidak dikarang dan kolom perbandingan tetap terbuka apabila hasil pengecekan manual ingin ditambahkan.

### Analisis Perbandingan
1. **Mengapa rute terpendek (`OSM-R1`) dipilih?**  
   Berdasarkan formulasi matematis **algoritma Dijkstra berbobot jarak (km)**, `OSM-R1` menghasilkan nilai fungsi objektif minimum mutlak (**13,986 km**) dibandingkan seluruh koridor alternatif lain yang ditemukan.
2. **Seberapa besar perbedaan jaraknya?**  
   * Terhadap `OSM-R2` (koridor *Deltamas Boulevard*): lebih pendek **1,841 km** (−11,6% dari `OSM-R2`).  
   * Terhadap `OSM-R3` (koridor *Jl. Raya Cibarusah – Pilar*): lebih pendek **2,869 km**.  
   * Terhadap `OSM-R4` (koridor *Cibarusah – Al-Mukhlisin*): lebih pendek **4,639 km**.  
   * Terhadap `OSM-R5` (koridor *Cibarusah – Raya Industri*): lebih pendek **7,713 km**.  
   * Terhadap `OSRM-R1` (validasi waktu tempuh): lebih pendek **8,859 km**.
3. **Jalan atau persimpangan yang membedakan rute:**  
   Percabangan utama terjadi sejak awal di sekitar Rumah (`R → P10` vs `R → P9`), di `P14` (arah tengah lewat *Jl. H Nibon – Trembesi – Kapuk Timur* pada `OSM-R1` vs arah selatan lewat *Deltamas Boulevard* pada `OSM-R2`), serta di `P10` (arah utara menuju *Jl. Raya Cibarusah* pada `OSM-R3`, `OSM-R4`, dan `OSM-R5`).
4. **Apakah rute alternatif memiliki kelebihan lain?**  
   **Ya.** Meskipun lebih panjang, `OSM-R2` (**15,827 km**) lebih banyak melintasi jalan boulevard lebar (*Jl. Deltamas Boulevard*), sementara `OSRM-R1` & `OSRM-R2` dirancang melalui jalan arteri berkecepatan lebih tinggi dengan lebih sedikit persimpangan sempit/gang.
5. **Apakah rute terpendek berdasarkan jarak juga paling cepat?**  
   **Tidak dapat disimpulkan demikian.** Bobot yang digunakan pada algoritma Dijkstra dalam tugas ini adalah **jarak fisik (km)**, bukan waktu tempuh atau kecepatan rata-rata. Karena `OSM-R1` melewati **108 segmen jalan** (termasuk jalan penghubung/lokal dan perumahan), waktu tempuhnya belum tentu lebih cepat dibandingkan `OSM-R2` atau rute OSRM yang lebih lancar.
6. **Pengaruh kondisi lalu lintas terhadap keputusan perjalanan:**  
   Kemacetan jam sibuk (*peak hour*), lampu lalu lintas, perbaikan jalan, atau hambatan di kawasan industri/pasar (misalnya di koridor *Jl. Raya Cibarusah* atau *Jl. Raya Industri*) dapat mengubah bobot waktu tempuh secara signifikan. Dengan demikian, **kesimpulan optimasi Dijkstra dalam laporan ini secara ketat berlaku untuk kriteria *jarak terpendek (km)***, sedangkan estimasi waktu tempuh dari OSRM hanya berfungsi sebagai informasi pembanding.

---

---

## 12. Analisis *What-If*: Penutupan Ruas Utama (*Road Closure*)

**Alasan Skenario:** Menguji ketahanan rute optimal `OSM-R1` (`13,98583 km`) apabila salah satu ruas jalan ditutup sementara (misalnya perbaikan jalan, kecelakaan, atau banjir) serta mengidentifikasi **ruas paling kritis (*most vital link*)**.

### Tabel Dampak Penutupan 1 Ruas pada Rute Optimal `OSM-R1`

| Ruas Ditutup | Nama Jalan Utama | Panjang Ruas (km) | Status Jaringan | Jarak Baru (km) | Selisih (+km) | Kenaikan (%) |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: |
| `R → P10` | Tidak tersedia pada sumber | 0.10426 | Terhubung (Ada Rute Pengalihan) | 14.75213 | +0.76630 | +5.48% |
| `P10 → P11` | Tidak tersedia pada sumber | 0.97702 | Terhubung (Ada Rute Pengalihan) | 14.75213 | +0.76630 | +5.48% |
| `P11 → P14` | Tidak tersedia pada sumber | 0.18355 | Terhubung (Ada Rute Pengalihan) | 15.99527 | +2.00944 | +14.37% |
| `P14 → P16` | Tidak tersedia pada sumber | 4.91651 | Terhubung (Ada Rute Pengalihan) | 14.70172 | +0.71589 | +5.12% |
| `P16 → P17` | Tidak tersedia pada sumber | 0.44571 | Terhubung (Ada Rute Pengalihan) | 14.70172 | +0.71589 | +5.12% |
| `P17 → P25` | Jalan H Nibon -> Jalan Trembesi -> Jalan Kapuk Timur | 4.59807 | Terhubung (Ada Rute Pengalihan) | 14.70172 | +0.71589 | +5.12% |
| `P25 → P26` | Orange County Boulevard -> Jalan Deltamas Boulevard | 0.48643 | Terhubung (Ada Rute Pengalihan) | 14.70172 | +0.71589 | +5.12% |
| `P26 → P28` | Jalan Deltamas Boulevard | 0.68491 | Terhubung (Ada Rute Pengalihan) | 14.70172 | +0.71589 | +5.12% |
| `P28 → P29` | Jalan Deltamas Boulevard | 0.02659 | Terhubung (Ada Rute Pengalihan) | 15.06107 | +1.07524 | +7.69% |
| `P29 → P30` | Jalan Ganesha Boulevard | 0.36384 | Terhubung (Ada Rute Pengalihan) | 15.06107 | +1.07524 | +7.69% |
| `P30 → P31` | Jalan Ganesha Boulevard | 1.16181 | Terhubung (Ada Rute Pengalihan) | 14.64368 | +0.65785 | +4.70% |
| `P31 → P32` | Tidak tersedia pada sumber | 0.01509 | Terhubung (Ada Rute Pengalihan) | 14.64368 | +0.65785 | +4.70% |
| `P32 → K` | Tidak tersedia pada sumber | 0.02204 | PUTUS TOTAL (Tidak ada jalur) | — | — | — |

### Sorotan Skenario Utama & Temuan Kritis
1. **Penutupan Ruas Terpanjang `P14 → P16` (`4,917 km`):**
   * **Rute pengalihan baru:** `R → P10 → P11 → P14 → P19 → P20 → P21 → P23 → P24 → P27 → P28 → P29 → P30 → P31 → P32 → K`
   * **Total jarak baru:** **`14.70172 km`** (bertambah **+0.71589 km** atau **+5.12%**).
2. **Penutupan Ruas `P17 → P25` (`4,598 km`, koridor Jl. H Nibon – Trembesi – Kapuk Timur):**
   * **Rute pengalihan baru:** `R → P10 → P11 → P14 → P19 → P20 → P21 → P23 → P24 → P27 → P28 → P29 → P30 → P31 → P32 → K`
   * **Total jarak baru:** **`14.70172 km`** (bertambah **+0.71589 km** atau **+5.12%**).
3. **Titik Paling Kritis (*Single Point of Failure*):** Ruas **`P32 → K`** (akses akhir menuju gerbang Kampus) menyebabkan konektivitas **PUTUS TOTAL** pada graf 5-koridor apabila ditutup karena seluruh alternatif rute bermuara di `P32 → K`.

![Analisis What-If Penutupan Ruas](hasil_sp/peta_whatif_penutupan_ruas.png)

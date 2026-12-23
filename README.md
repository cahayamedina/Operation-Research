# 📊 Tugas Operasi Riset — Analisis Kuantitatif & Optimasi Sistem

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Metode](https://img.shields.io/badge/Metode-Antrian%20%7C%20Dijkstra%20%7C%20Max%20Flow-27AE60)
![Status](https://img.shields.io/badge/Status-Verified%20%26%20Reproducible-success)

Repositori ini berisi implementasi kode Python, verifikasi komputasi, data observasi, dan visualisasi untuk tugas mata kuliah **Operasi Riset (Program Studi Sains Data)**. Seluruh algoritma ditulis secara eksplisit (*step-by-step*) untuk memverifikasi perhitungan manual pada laporan [Laporan_Riset_Operasi.docx](Laporan_Riset_Operasi.docx).

---

## 🧭 Navigasi Cepat

* [📌 Alur Kerja & Arsitektur](#-alur-kerja--arsitektur)
* [📁 Struktur Direktori](#-struktur-direktori)
* [📘 Studi Kasus 1: Case Utama (Pusat Distribusi & Logistik)](#-studi-kasus-1-case-utama-pusat-distribusi--logistik)
* [📗 Studi Kasus 2: Case Mandiri (Call Centre & Jaringan Jalan Nyata OSM)](#-studi-kasus-2-case-mandiri-call-centre--jaringan-jalan-nyata-osm)
* [🚀 Cara Menjalankan](#-cara-menjalankan)

---

## 📌 Alur Kerja & Arsitektur

```mermaid
flowchart LR
    A["Data Primer & Geografis<br/>(CSV, OSM Overpass, OSRM)"] --> B["Pemodelan Matematis<br/>(M/M/c, Dijkstra, Edmonds-Karp)"]
    B --> C["Verifikasi Independen<br/>(Monte Carlo, Brute Force, LP)"]
    C --> D["Analisis What-If & Sensitivitas<br/>(Lonjakan λ, Tutup Ruas, Min-Cut)"]
    D --> E["Luaran Visual & Laporan<br/>(Notebook, PNG, HTML Map, DOCX)"]
```

---

## 📁 Struktur Direktori

```text
RO/
├── data/
│   ├── Case_Mandiri/
│   │   └── simulated_call_centre.csv        # 51.708 panggilan call centre (261 hari)
│   └── Case_utama/
├── src/
│   ├── Case_Utama.ipynb                     # Verifikasi Case Utama (Antrian, Dijkstra, Max Flow)
│   └── Case_Mandiri.ipynb                   # Verifikasi Case Mandiri (Antrian M/M/4 & Dijkstra OSM)
├── ouput/
│   ├── hasil_case_utama/                    # Tabel CSV & grafik PNG Case Utama
│   └── hasil_case_mandiri/                  # Tabel CSV, grafik PNG, & peta interaktif HTML
├── Detail_Iterasi_Dijkstra_Rumah_Kampus.md  # Detail 34 iterasi Dijkstra & What-If
├── Instruksi_Tugas_Operasi_Riset.md         # Dokumen instruksi & rubrik tugas
├── Laporan_Riset_Operasi.docx               # Laporan akhir format Word
├── .gitignore
└── README.md
```

---

## 📘 Studi Kasus 1: Case Utama (Pusat Distribusi & Logistik)

Notebook: **[`src/Case_Utama.ipynb`](src/Case_Utama.ipynb)**

| Modul | Metode Utama | Verifikasi Independen | Hasil Kunci |
| :--- | :--- | :--- | :--- |
| **1. Teori Antrian** | `M/M/1` vs `M/M/2` ($\lambda=12, \mu=15$) | Simulasi Monte Carlo ($n=10^6$) | Penambahan 1 server memangkas $W_q$ **95,24%** ($16{,}00 \to 0{,}76$ mnt) |
| **2. Shortest Path** | Algoritma Dijkstra Manual (`A → F`) | *Brute Force* DFS (20 jalur) | Jarak terpendek **13 km** (2 jalur seri: `A→C→B→E→F` & `A→C→B→D→E→F`) |
| **3. Maximum Flow** | Edmonds-Karp BFS (`S → T`) | Enumerasi *Min-Cut* & LP (`HiGHS`) | Kapasitas maks **18 unit/hari** (*bottleneck* pada `S–A` & `S–B`) |

<details>
<summary>🔍 Klik untuk melihat pratinjau grafik & keluaran Case Utama</summary>

* **Antrian:** [`fig_antrian_perbandingan.png`](ouput/hasil_case_utama/fig_antrian_perbandingan.png) | [`fig_antrian_whatif.png`](ouput/hasil_case_utama/fig_antrian_whatif.png)
* **Shortest Path:** [`fig_sp_iterasi_seri.png`](ouput/hasil_case_utama/fig_sp_iterasi_seri.png) | [`fig_sp_optimal.png`](ouput/hasil_case_utama/fig_sp_optimal.png)
* **Maximum Flow:** [`fig_mf_iterasi.png`](ouput/hasil_case_utama/fig_mf_iterasi.png) | [`fig_mf_hasil.png`](ouput/hasil_case_utama/fig_mf_hasil.png)

</details>

---

## 📗 Studi Kasus 2: Case Mandiri (Call Centre & Jaringan Jalan Nyata OSM)

Notebook: **[`src/Case_Mandiri.ipynb`](src/Case_Mandiri.ipynb)**

### Soal 1 — Teori Antrian (`simulated_call_centre.csv`)
* **Dataset:** **51.708 panggilan** selama **261 hari kerja** (`08:00–18:00`), dengan $c = 4$ agent aktif bersamaan.
* **Parameter Empiris:** $\lambda = 19{,}8115$/jam ($CV = 1{,}04$) dan $\mu = 12{,}0360$/jam per agent ($CV = 1{,}00$).
* **Hasil Model `M/M/4`:** $\rho = 41{,}15\%$, $W_q = \mathbf{12{,}55\text{ detik}}$ ($W_q$ empiris $= 17{,}03$ detik akibat fluktuasi harian 115–297 panggilan/hari).
* **Trade-off SLA ($\le 60$ detik):** `c = 4` adalah konfigurasi termurah yang memenuhi SLA (`c = 3` menghasilkan $W_q = 64{,}42$ detik). Pada hari puncak ($\lambda = 29{,}7$/jam), $W_q$ mencapai **60,32 detik** (batas SLA terlewati di $\lambda \approx 29{,}67$/jam).

<details>
<summary>📊 Klik untuk melihat file luaran Soal 1 (Teori Antrian)</summary>

* Lampiran Data Mentah Hari Pertama (`2021-01-01`): [`antrian_sampel_data_mentah.csv`](ouput/hasil_case_mandiri/antrian_sampel_data_mentah.csv)
* Verifikasi Analitik & *What-If*: [`antrian_mm4_verifikasi.csv`](ouput/hasil_case_mandiri/antrian_mm4_verifikasi.csv) | [`antrian_cc_whatif.csv`](ouput/hasil_case_mandiri/antrian_cc_whatif.csv)
* Grafik: [`fig_cc_distribusi.png`](ouput/hasil_case_mandiri/fig_cc_distribusi.png) | [`fig_cc_perbandingan.png`](ouput/hasil_case_mandiri/fig_cc_perbandingan.png) | [`fig_cc_whatif.png`](ouput/hasil_case_mandiri/fig_cc_whatif.png)

</details>

### Soal 2 — *Shortest Path* Jaringan Jalan Nyata (Rumah → Kampus)
* **Koordinat Tetap:** Rumah `(-6.392536, 107.119933)` → Kampus `(-6.354274, 107.198423)` (moda sepeda motor / non-tol).
* **Graf OpenStreetMap:** **10.747 node** & **25.711 directed edge**, dikontraksi menjadi **34 titik potong** (`R`, `P1`–`P32`, `K`) dan **51 segmen** untuk verifikasi iterasi Dijkstra 0–34.
* **Rute Optimal (`OSM-R1`):** **`13,98583 km`** (lebih pendek 1,84 km dari `OSM-R2` dan 8,86 km dari rute optimasi waktu `OSRM-R1`).
* **Peta Interaktif:** Buka **[`ouput/hasil_case_mandiri/peta_interaktif_rumah_kampus.html`](ouput/hasil_case_mandiri/peta_interaktif_rumah_kampus.html)** di browser untuk meninjau rute & detail tiap segmen jalan.

<details>
<summary>🗺️ Klik untuk melihat daftar visualisasi & tabel iterasi Soal 2 (Shortest Path)</summary>

* Dokumen Rincian 34 Iterasi & *What-If*: [`Detail_Iterasi_Dijkstra_Rumah_Kampus.md`](Detail_Iterasi_Dijkstra_Rumah_Kampus.md)
* Peta Awal Netral & Peta Optimal: [`peta_titik_potong_bobot_netral.png`](ouput/hasil_case_mandiri/peta_titik_potong_bobot_netral.png) | [`peta_titik_potong_bobot.png`](ouput/hasil_case_mandiri/peta_titik_potong_bobot.png)
* Visualisasi Seluruh 34 Iterasi (5 Panel): [`part1`](ouput/hasil_case_mandiri/iterasi_dijkstra_part1.png) · [`part2`](ouput/hasil_case_mandiri/iterasi_dijkstra_part2.png) · [`part3`](ouput/hasil_case_mandiri/iterasi_dijkstra_part3.png) · [`part4`](ouput/hasil_case_mandiri/iterasi_dijkstra_part4.png) · [`part5`](ouput/hasil_case_mandiri/iterasi_dijkstra_part5.png)
* Skenario *What-If* Penutupan Ruas: [`peta_whatif_penutupan_ruas.png`](ouput/hasil_case_mandiri/peta_whatif_penutupan_ruas.png)

</details>

---

## 🚀 Cara Menjalankan

1. **Instalasi dependensi Python:**
   ```bash
   pip install numpy pandas matplotlib scipy networkx folium jupyter
   ```
2. **Buka dan jalankan notebook:**
   ```bash
   jupyter notebook src/Case_Utama.ipynb
   jupyter notebook src/Case_Mandiri.ipynb
   ```
3. **Buka peta interaktif:** Klik langsung [`ouput/hasil_case_mandiri/peta_interaktif_rumah_kampus.html`](ouput/hasil_case_mandiri/peta_interaktif_rumah_kampus.html) melalui browser.

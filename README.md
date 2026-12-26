# Tugas Operasi Riset — Analisis Kuantitatif & Optimasi Sistem

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Metode](https://img.shields.io/badge/Metode-Antrian%20%7C%20Dijkstra%20%7C%20Max%20Flow-27AE60)
![Status](https://img.shields.io/badge/Status-Verified%20%26%20Reproducible-success)

Repositori ini berisi implementasi kode Python, verifikasi komputasi, data observasi, visualisasi, serta laporan akhir ([`Laporan_Riset_Operasi.pdf`](Laporan_Riset_Operasi.pdf)) untuk tugas mata kuliah **Operasi Riset (Program Studi Sains Data)**. Seluruh algoritma ditulis secara eksplisit (*step-by-step*) sebagai verifikasi terhadap perhitungan manual pada laporan.

---

## Navigasi Cepat

* [Alur Kerja & Arsitektur](#alur-kerja--arsitektur)
* [Struktur Direktori](#struktur-direktori)
* [Studi Kasus 1: Case Utama (Pusat Distribusi & Logistik)](#studi-kasus-1-case-utama-pusat-distribusi--logistik)
* [Studi Kasus 2: Case Mandiri (Call Centre, OSM & Jaringan Transportasi)](#studi-kasus-2-case-mandiri-call-centre-osm--jaringan-transportasi)
* [Cara Menjalankan](#cara-menjalankan)

---

## Alur Kerja & Arsitektur

```mermaid
flowchart LR
    A["Data Input<br/>(Excel, CSV, OSM Overpass, OSRM)"] --> B["Pemodelan Matematis<br/>(M/M/c, Dijkstra, Edmonds-Karp)"]
    B --> C["Verifikasi Independen<br/>(Monte Carlo, Brute Force, LP HiGHS)"]
    C --> D["Analisis What-If & Sensitivitas<br/>(Lonjakan λ, Tutup Ruas, Min-Cut)"]
    D --> E["Luaran Visual & Tabel<br/>(Notebook, PNG, HTML Map, CSV)"]
```

---

## Struktur Direktori

```text
RO/
├── data/
│   ├── Case_Mandiri/
│   │   ├── Maximum_Flow.xlsx                  # Jaringan transportasi 13 simpul, 19 busur
│   │   └── simulated_call_centre.csv          # 51.708 panggilan call centre (261 hari kerja)
│   └── Case_utama/
│       └── All Case Utama.xlsx                # Dataset asli studi kasus utama
├── src/
│   ├── Case_Utama.ipynb                       # Verifikasi Case Utama (Antrian, Dijkstra, Max Flow)
│   └── Case_Mandiri.ipynb                     # Verifikasi Case Mandiri (Antrian M/M/4, Dijkstra OSM, Max Flow)
├── ouput/
│   ├── hasil_case_utama/
│   │   ├── 1_teori_antrian/                   # Grafik & tabel CSV Teori Antrian (Case Utama)
│   │   ├── 2_shortest_path/                   # Grafik & tabel CSV Dijkstra (Case Utama)
│   │   └── 3_maximum_flow/                    # Grafik & tabel CSV Edmonds-Karp (Case Utama)
│   └── hasil_case_mandiri/
│       ├── 1_teori_antrian/                   # Grafik & tabel CSV Call Centre M/M/4
│       ├── 2_shortest_path/                   # Grafik, peta interaktif HTML, JSON OSM/OSRM, & tabel CSV
│       └── 3_maximum_flow/                    # Grafik & tabel CSV Edmonds-Karp (Source 1 -> Sink 3)
├── Laporan_Riset_Operasi.pdf                  # Laporan akhir tugas Operasi Riset (PDF)
├── .gitignore
└── README.md
```

---

## Studi Kasus 1: Case Utama (Pusat Distribusi & Logistik)

Notebook: **[`src/Case_Utama.ipynb`](src/Case_Utama.ipynb)**

| Modul | Metode Utama | Verifikasi Independen | Ringkasan Hasil |
| :--- | :--- | :--- | :--- |
| **1. Teori Antrian** | `M/M/1` vs `M/M/2` ($\lambda=12, \mu=15$) | Simulasi Monte Carlo ($n=10^6$) | Penambahan 1 server memangkas $W_q$ **95,24%** ($16{,}00 \to 0{,}76$ menit) |
| **2. Shortest Path** | Algoritma Dijkstra Manual (`A → F`) | *Brute Force* DFS (20 jalur) | Jarak terpendek **13 km** (2 jalur seri: `A→C→B→E→F` & `A→C→B→D→E→F`) |
| **3. Maximum Flow** | Edmonds-Karp BFS (`S → T`) | Enumerasi *Min-Cut* & LP (`HiGHS`) | Kapasitas maks **18 unit/hari** (*bottleneck* pada `S–A` & `S–B`) |

<details>
<summary>Lihat daftar keluaran grafik & tabel Case Utama (per subfolder)</summary>

* **1. Teori Antrian (`ouput/hasil_case_utama/1_teori_antrian/`):**
  * Grafik: [`fig_antrian.png`](ouput/hasil_case_utama/1_teori_antrian/fig_antrian.png) · [`fig_antrian_perbandingan.png`](ouput/hasil_case_utama/1_teori_antrian/fig_antrian_perbandingan.png) · [`fig_antrian_whatif.png`](ouput/hasil_case_utama/1_teori_antrian/fig_antrian_whatif.png)
  * Tabel: [`antrian_mm1_mmc.csv`](ouput/hasil_case_utama/1_teori_antrian/antrian_mm1_mmc.csv) · [`antrian_whatif.csv`](ouput/hasil_case_utama/1_teori_antrian/antrian_whatif.csv)
* **2. Shortest Path (`ouput/hasil_case_utama/2_shortest_path/`):**
  * Grafik: [`fig_jaringan_sp.png`](ouput/hasil_case_utama/2_shortest_path/fig_jaringan_sp.png) · [`fig_sp_iterasi_seri.png`](ouput/hasil_case_utama/2_shortest_path/fig_sp_iterasi_seri.png) · [`fig_sp_optimal.png`](ouput/hasil_case_utama/2_shortest_path/fig_sp_optimal.png) · [`fig_sp_whatif.png`](ouput/hasil_case_utama/2_shortest_path/fig_sp_whatif.png) · [`fig_sp_whatif_tutup_ruas.png`](ouput/hasil_case_utama/2_shortest_path/fig_sp_whatif_tutup_ruas.png)
  * Tabel: [`sp_iterasi_dijkstra.csv`](ouput/hasil_case_utama/2_shortest_path/sp_iterasi_dijkstra.csv) · [`sp_semua_jalur.csv`](ouput/hasil_case_utama/2_shortest_path/sp_semua_jalur.csv) · [`sp_whatif_tutup1.csv`](ouput/hasil_case_utama/2_shortest_path/sp_whatif_tutup1.csv)
* **3. Maximum Flow (`ouput/hasil_case_utama/3_maximum_flow/`):**
  * Grafik: [`fig_jaringan_mf.png`](ouput/hasil_case_utama/3_maximum_flow/fig_jaringan_mf.png) · [`fig_mf_iterasi.png`](ouput/hasil_case_utama/3_maximum_flow/fig_mf_iterasi.png) · [`fig_mf_hasil.png`](ouput/hasil_case_utama/3_maximum_flow/fig_mf_hasil.png) · [`fig_mf_whatif_diminishing.png`](ouput/hasil_case_utama/3_maximum_flow/fig_mf_whatif_diminishing.png) · [`fig_mf_whatif_ekspansi.png`](ouput/hasil_case_utama/3_maximum_flow/fig_mf_whatif_ekspansi.png)
  * Tabel: [`mf_iterasi_edmonds_karp.csv`](ouput/hasil_case_utama/3_maximum_flow/mf_iterasi_edmonds_karp.csv) · [`maxflow_tabel_aliran.csv`](ouput/hasil_case_utama/3_maximum_flow/maxflow_tabel_aliran.csv) · [`maxflow_semua_potongan.csv`](ouput/hasil_case_utama/3_maximum_flow/maxflow_semua_potongan.csv) · [`maxflow_whatif_ekspansi.csv`](ouput/hasil_case_utama/3_maximum_flow/maxflow_whatif_ekspansi.csv)

</details>

---

## Studi Kasus 2: Case Mandiri (Call Centre, OSM & Jaringan Transportasi)

Notebook: **[`src/Case_Mandiri.ipynb`](src/Case_Mandiri.ipynb)**

### Ringkasan Hasil Utama

| Soal | Topik & Sumber Data | Ringkasan Hasil |
| :--- | :--- | :--- |
| **Soal 1** | **Teori Antrian (`M/M/4`)** — `simulated_call_centre.csv` (51.708 panggilan, 261 hari kerja) | $\lambda = 19{,}8115$/jam, $\mu = 12{,}0360$/jam, $\rho = 41{,}15\%$, $W_q = \mathbf{12{,}55\text{ dtk}}$ ($W_q$ empiris $17{,}03$ dtk). `c = 4` adalah konfigurasi termurah yang memenuhi SLA $\le 60$ detik (batas terlewati pada $\lambda \approx 29{,}67$/jam). |
| **Soal 2** | **Shortest Path (Dijkstra)** — Jaringan Jalan OSM **Lapangan → Kampus** (`-6.393021, 107.119882` → `-6.354274, 107.198423`) | Graf berarah OSM (10.747 node, 25.711 edge) dikontraksi menjadi 34 titik potong & 51 segmen. Rute optimal **`OSM-R1` = `14,01659 km`** (lebih pendek 1,78 km dari `OSM-R2` dan 8,78 km dari rute waktu tempuh `OSRM-R1`). |
| **Soal 3** | **Maximum Flow (Edmonds-Karp)** — `Maximum_Flow.xlsx` (13 simpul, 19 busur, `Source = 1 → Sink = 3`) | Aliran maksimum = **`700`** dalam 2 iterasi BFS, terverifikasi identik oleh LP (`700.0`). *Min-Cut* pada busur **`5 → 9` (`400`)** dan **`11 → 3` (`300`)**. Ekspansi ke `1.200` membutuhkan total `+750` (`5→9 +250`, `11→3 +300`, `12→6 +200`). |

<details>
<summary>Lihat daftar keluaran Soal 1 — Teori Antrian (ouput/hasil_case_mandiri/1_teori_antrian/)</summary>

* Grafik: [`fig_cc_distribusi.png`](ouput/hasil_case_mandiri/1_teori_antrian/fig_cc_distribusi.png) · [`fig_cc_perbandingan.png`](ouput/hasil_case_mandiri/1_teori_antrian/fig_cc_perbandingan.png) · [`fig_cc_whatif.png`](ouput/hasil_case_mandiri/1_teori_antrian/fig_cc_whatif.png)
* Tabel: [`antrian_mm4_verifikasi.csv`](ouput/hasil_case_mandiri/1_teori_antrian/antrian_mm4_verifikasi.csv) · [`antrian_cc_whatif.csv`](ouput/hasil_case_mandiri/1_teori_antrian/antrian_cc_whatif.csv)

</details>

<details>
<summary>Lihat daftar keluaran & peta interaktif Soal 2 — Shortest Path (ouput/hasil_case_mandiri/2_shortest_path/)</summary>

* **Peta Interaktif Folium (buka di browser):** [`peta_interaktif_rumah_kampus.html`](ouput/hasil_case_mandiri/2_shortest_path/peta_interaktif_rumah_kampus.html)
* **Peta Statis & Titik Potong:** [`peta_titik_potong_bobot_netral.png`](ouput/hasil_case_mandiri/2_shortest_path/peta_titik_potong_bobot_netral.png) · [`peta_titik_potong_bobot.png`](ouput/hasil_case_mandiri/2_shortest_path/peta_titik_potong_bobot.png) · [`peta_statis_rute_alternatif.png`](ouput/hasil_case_mandiri/2_shortest_path/peta_statis_rute_alternatif.png) · [`peta_whatif_penutupan_ruas.png`](ouput/hasil_case_mandiri/2_shortest_path/peta_whatif_penutupan_ruas.png)
* **Visualisasi Seluruh 34 Iterasi Dijkstra (5 Panel):** [`part1`](ouput/hasil_case_mandiri/2_shortest_path/iterasi_dijkstra_part1.png) · [`part2`](ouput/hasil_case_mandiri/2_shortest_path/iterasi_dijkstra_part2.png) · [`part3`](ouput/hasil_case_mandiri/2_shortest_path/iterasi_dijkstra_part3.png) · [`part4`](ouput/hasil_case_mandiri/2_shortest_path/iterasi_dijkstra_part4.png) · [`part5`](ouput/hasil_case_mandiri/2_shortest_path/iterasi_dijkstra_part5.png)
* **Tabel CSV:** [`tabel_titik_potong_manual.csv`](ouput/hasil_case_mandiri/2_shortest_path/tabel_titik_potong_manual.csv) · [`tabel_edges_graf_manual.csv`](ouput/hasil_case_mandiri/2_shortest_path/tabel_edges_graf_manual.csv) · [`tabel_iterasi_dijkstra_ringkas.csv`](ouput/hasil_case_mandiri/2_shortest_path/tabel_iterasi_dijkstra_ringkas.csv) · [`tabel_iterasi_dijkstra_lengkap.csv`](ouput/hasil_case_mandiri/2_shortest_path/tabel_iterasi_dijkstra_lengkap.csv) · [`tabel_perhitungan_total_jarak.csv`](ouput/hasil_case_mandiri/2_shortest_path/tabel_perhitungan_total_jarak.csv) · [`tabel_perbandingan_rute_detail.csv`](ouput/hasil_case_mandiri/2_shortest_path/tabel_perbandingan_rute_detail.csv) · [`tabel_whatif_penutupan_ruas.csv`](ouput/hasil_case_mandiri/2_shortest_path/tabel_whatif_penutupan_ruas.csv)

</details>

<details>
<summary>Lihat daftar keluaran Soal 3 — Maximum Flow (ouput/hasil_case_mandiri/3_maximum_flow/)</summary>

* Grafik: [`fig_mf_mandiri_awal.png`](ouput/hasil_case_mandiri/3_maximum_flow/fig_mf_mandiri_awal.png) · [`fig_mf_mandiri_iterasi.png`](ouput/hasil_case_mandiri/3_maximum_flow/fig_mf_mandiri_iterasi.png) · [`fig_mf_mandiri_hasil.png`](ouput/hasil_case_mandiri/3_maximum_flow/fig_mf_mandiri_hasil.png) · [`fig_mf_mandiri_whatif.png`](ouput/hasil_case_mandiri/3_maximum_flow/fig_mf_mandiri_whatif.png)
* Tabel: [`mf_mandiri_iterasi.csv`](ouput/hasil_case_mandiri/3_maximum_flow/mf_mandiri_iterasi.csv) · [`mf_mandiri_tabel_aliran.csv`](ouput/hasil_case_mandiri/3_maximum_flow/mf_mandiri_tabel_aliran.csv) · [`mf_mandiri_whatif_sensitivitas.csv`](ouput/hasil_case_mandiri/3_maximum_flow/mf_mandiri_whatif_sensitivitas.csv) · [`mf_mandiri_whatif_ekspansi.csv`](ouput/hasil_case_mandiri/3_maximum_flow/mf_mandiri_whatif_ekspansi.csv)

</details>

---

## Cara Menjalankan

1. **Instalasi dependensi Python:**
   ```bash
   pip install numpy pandas matplotlib scipy networkx folium openpyxl jupyter
   ```
2. **Jalankan notebook dari folder `src/`:**
   ```bash
   jupyter notebook src/Case_Utama.ipynb
   jupyter notebook src/Case_Mandiri.ipynb
   ```
3. **Buka peta interaktif:** Klik langsung [`ouput/hasil_case_mandiri/2_shortest_path/peta_interaktif_rumah_kampus.html`](ouput/hasil_case_mandiri/2_shortest_path/peta_interaktif_rumah_kampus.html) melalui browser.
4. **Baca laporan akhir:** Buka [`Laporan_Riset_Operasi.pdf`](Laporan_Riset_Operasi.pdf).

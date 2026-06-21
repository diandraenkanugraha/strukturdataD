# NEXUS: Mesin Benchmarking Struktur Data

**NEXUS** adalah aplikasi berbasis **Streamlit** yang berfungsi sebagai mesin *benchmarking* untuk membandingkan performa empat struktur data dalam tiga operasi utama: **Insertion**, **Searching**, dan **Deletion**.

## Struktur Data yang Diuji

| Struktur Data        | Jenis Operasi                  | Kompleksitas (Rata-rata) |
|----------------------|--------------------------------|--------------------------|
| **ArrayDS**          | Linear / Binary Search         | O(n) / O(log n)          |
| **HashTableDS**      | Open Addressing (Linear Probe) | O(1) amortisasi          |
| **BinarySearchTreeDS** | BST standar (3-case delete)  | O(log n) ~ O(n)          |
| **AVLTreeDS**        | Self-balancing (4 rotasi)      | O(log n)                 |

## Fitur Utama

- Benchmark otomatis untuk dataset **Random**, **Sorted**, dan **Descending**
- Visualisasi interaktif (ECharts, Plotly, AGraph)
- Analisis performa dengan insight tekstual otomatis
- Perbandingan tinggi pohon BST vs AVL
- Visualisasi bucket hash table
- Podium peringkat struktur data tercepat
- Tampilan bertema *Cyberpunk*

## Teknologi yang Digunakan

- **Python 3.10+**
- **Streamlit** — antarmuka web interaktif
- **Plotly** — grafik scaling & heatmap
- **ECharts** — diagram batang animasi
- **Streamlit-AGraph** — visualisasi pohon BST & AVL
- **Pandas** — manipulasi data hasil benchmark

## Cara Menjalankan

```bash
pip install streamlit streamlit-echarts==0.4.0 streamlit-agraph plotly pandas
streamlit run app.py
```

## Anggota Kelompok 1

| Nama                           | NIM         |
|--------------------------------|-------------|
| Diandra Enka Nugraha           | 2530801104  |
| Muhammad Majid Baihaqi         | 2530801092  |
| Mohammad Farizul Haq           | 2530801084  |
| Muhammad Toro Haikal           | 2530801086  |
| Wahyu                          | 2530801103  |

## Dosen Pengampu

**Muhammad Iszul Wilsa, S.Si, M.Cs.**

## Lisensi

Proyek ini dibuat untuk memenuhi tugas UAS mata kuliah Struktur Data — Program Studi Informatika, UIN Siber Syekh Nurjati Cirebon, 2026.

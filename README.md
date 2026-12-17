# Analisis Struktur Jaringan Rantai Pasok Industri Manufaktur

**Proyek Graf Sains Data – Kelompok 6, Kelas 2023 C**  
S1 Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya

## Deskripsi Proyek

Proyek ini menganalisis jaringan rantai pasok industri manufaktur untuk dua hal: mencari perusahaan yang berpengaruh (PageRank) dan memprediksi hubungan pasokan antarperusahaan yang belum teramati (link prediction) dengan GraphSAGE. Hasil model dibandingkan dengan metode heuristik topologi.

## Riwayat Progres

| Tanggal | Yang diunggah |
|---|---|
| 10 Desember 2026 | Proposal penelitian dan progres awal |
| 17 Desember 2026 | Laporan kemajuan dan kode progres: validasi data, EDA, visualisasi, baseline heuristik, serta progres model GNN, evaluasi, dan community detection |

**Tahap saat ini: implementasi (progres kode).** Notebook 04 dan 05 masih dalam pengerjaan.

## Isi Repository

| File | Isi | Colab |
|---|---|---|
| `Proposal_Proyek_Graf_Sains_Data_Kel.5.pdf` | Proposal penelitian | – |
| `GSD_Laporan_Kemajuan_kel 6.pdf` | Laporan kemajuan | – |
| `dataset/` | Data jaringan rantai pasok | – |
| `Notebook_01_Validasi_EDA_Visualisasi_revisi.ipynb` | 01–02: validasi data, EDA graf, visualisasi | [Buka](https://colab.research.google.com/drive/19pHGvDUMDVhFGTe8dFAVrNVOBe7xpng5?usp=sharing) |
| `03_split_fitur_baseline.ipynb` | Split edge, rekayasa fitur, PageRank, baseline heuristik | [Buka](https://colab.research.google.com/drive/1gI3w1nXARcBDCcIMH-Cl-18-gNk0AxgZ?usp=sharing) |
| `04_GNN_revisi.ipynb` | Model GraphSAGE untuk link prediction *(progres)* | [Buka](https://colab.research.google.com/drive/1R3tlTRdrHbohH1MApeX67_dmNwkF_bD_?usp=sharing) |
| `05_evaluasi_komunitas.ipynb` | Evaluasi dan community detection *(progres)* | [Buka](https://colab.research.google.com/drive/1mqir-emvxQI7cLiTGuWg5GMCpzEAnUbY?usp=sharing) |

## Pertanyaan Penelitian

Bagaimana kemampuan model GNN berbasis GraphSAGE dalam memprediksi hubungan pasokan antarperusahaan yang tidak teramati pada jaringan rantai pasok manufaktur anonim, dibandingkan dengan metode heuristik topologi seperti Common Neighbors, Jaccard, Adamic-Adar, dan Preferential Attachment?

## Dataset

Data sekunder berupa jaringan rantai pasok industri manufaktur yang telah dianonimkan.

File data ada di folder `dataset/`.

- `nodes_anon.csv`: 7.245 perusahaan
- `edges_anon.csv`: 43.926 hubungan pasokan berarah (43.922 setelah 4 self-loop dibuang)

Sumber: [Anon Network Repository](https://github.com/lx249/anon-network/tree/main/mim2025_network_challenge)

## Rencana Selanjutnya

- Menyelesaikan model GNN dan evaluasinya
- Membandingkan GNN dengan seluruh baseline heuristik pada split yang sama
- Ablation study dengan GCN dan GAT
- Menyelesaikan analisis community detection

## Alur Kode

Notebook dijalankan berurutan. Notebook 03, 04, dan 05 saling terhubung lewat folder `artifacts/`.

### 01–02: Validasi Data, EDA, dan Visualisasi

1. Memuat data dari repositori sumber
2. Memvalidasi data: data hilang, duplikat, self-loop, dan konsistensi ID
3. EDA graf: sparsity, degree, komponen, reciprocity, clustering, assortativity, homofili negara, dan jarak
4. Menghitung PageRank awal dari seluruh graf (hanya untuk eksplorasi)
5. Memvisualisasikan graf (arah, bobot, warna, ukuran node, tebal edge)

### 03: Split Edge, Fitur, dan Baseline Heuristik

1. Membersihkan data dan membuat indeks node
2. Membuat fitur atribut node (125 dimensi)
3. Membagi edge menjadi train/val/test (85/5/10, seed 42) dengan negatif 1:1 untuk val dan test
4. Menghitung in-degree, out-degree, dan PageRank dari edge train (total fitur 128 dimensi)
5. Menghitung baseline Common Neighbors, Jaccard, Adamic-Adar, dan Preferential Attachment
6. Menyimpan hasil ke `artifacts/`

### 04: Model GNN *(progres)*

- **Input:** `artifacts/` dari notebook 03
- **Encoder:** GraphSAGE 2 lapis, agregasi mean, bobot terpisah untuk pemasok (arah masuk) dan penerima (arah keluar)
- **Decoder:** MLP pada `[z_u ; z_v ; z_u * z_v]`, sehingga skor u→v berbeda dengan v→u
- **Training:** sebagian edge train disembunyikan sebagai target, lalu fitur struktural dihitung ulang tanpa edge tersebut
- **Output:** `outputs/07_gnn_training.png`, `outputs/gnn_results.json`, dan `artifacts/scores_gnn_{val,test}.csv`

### 05: Evaluasi dan Analisis Komunitas *(progres)*

- **Input:** `artifacts/` dari notebook 03 dan 04
- Membandingkan baseline dan GNN dengan ROC-AUC dan Average Precision (model dipilih dari validasi, hasil akhir dari test)
- Menampilkan perusahaan berpengaruh berdasarkan PageRank (α = 0,85)
- Mendeteksi komunitas dengan Louvain, lalu mengaitkannya dengan negara dan produk
- **Output:** tabel dan gambar di `outputs/`, serta `artifacts/komunitas_louvain.csv`

**Pencegahan kebocoran data:** mulai notebook 03, semua perhitungan berbasis struktur graf hanya memakai edge train. Edge val/test hanya untuk evaluasi.

## Cara Menjalankan

1. Buka notebook lewat tautan Colab di atas.
2. Notebook 01–02 bisa langsung dijalankan karena data diambil dari repositori sumber.
3. Untuk notebook 03, unggah `nodes_anon.csv` dan `edges_anon.csv` dari folder `dataset/`, lalu jalankan semua sel.
4. Unduh folder `artifacts/` hasil notebook 03 dan unggah ke sesi Colab notebook 04.
5. Unggah `artifacts/` hasil notebook 03 dan 04 ke sesi notebook 05.

## Teknologi

Python, Google Colab, pandas, NumPy, NetworkX, PyTorch, Matplotlib

## Anggota Kelompok

| Nama | NIM | Peran |
|---|---|---|
| Geisya Yuni Maura | 23031554058 | Ketua |
| Tanti Ayu Hardiningtyas | 23031554002 | Anggota |
| Shellomitha Sulvana Dewi | 23031554096 | Anggota |
| Saira Nashwa Ramadhani | 23031554237 | Anggota |

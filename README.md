# Analisis Struktur Jaringan Rantai Pasok Industri Manufaktur

**Proyek Graf Sains Data – Kelompok 5, Kelas 2023 C**  
S1 Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya

## Deskripsi Proyek

Proyek ini menganalisis jaringan rantai pasok industri manufaktur untuk dua hal: mencari perusahaan yang berpengaruh (PageRank) dan memprediksi hubungan pasokan antarperusahaan yang belum teramati (link prediction) dengan GraphSAGE. Hasil model dibandingkan dengan metode heuristik topologi.

## Riwayat Progres

| Tanggal | Yang diunggah |
|---|---|
| 10 Desember 2026 | Proposal penelitian dan progres awal |
| 17 Desember 2026 | Kode progres: validasi data, EDA, visualisasi, baseline heuristik, model GNN, serta evaluasi dan community detection |

**Tahap saat ini: implementasi (progres kode).** Hasil yang tercantum masih bersifat sementara.

## Isi Repository

| File | Isi | Colab |
|---|---|---|
| `Proposal_Proyek_Graf_Sains_Data_Kel.5.pdf` | Proposal penelitian | – |
| `Notebook_01_Validasi_EDA_Visualisasi_revisi.ipynb` | 01–02: validasi data, EDA graf, visualisasi | [Buka](https://colab.research.google.com/drive/19pHGvDUMDVhFGTe8dFAVrNVOBe7xpng5?usp=sharing) |
| `03_split_fitur_baseline.ipynb` | Split edge, rekayasa fitur, PageRank, baseline heuristik | [Buka](https://colab.research.google.com/drive/1gI3w1nXARcBDCcIMH-Cl-18-gNk0AxgZ?usp=sharing) |
| `04_gnn.ipynb` | Model GraphSAGE terarah untuk link prediction | [Buka](https://colab.research.google.com/drive/1R3tlTRdrHbohH1MApeX67_dmNwkF_bD_?usp=sharing) |
| `05_evaluasi_komunitas.ipynb` | Evaluasi dan community detection | [Buka](https://colab.research.google.com/drive/1mqir-emvxQI7cLiTGuWg5GMCpzEAnUbY?usp=sharing) |

## Pertanyaan Penelitian

Bagaimana kemampuan model GNN berbasis GraphSAGE dalam memprediksi hubungan pasokan antarperusahaan yang tidak teramati pada jaringan rantai pasok manufaktur anonim, dibandingkan dengan metode heuristik topologi seperti Common Neighbors, Jaccard, Adamic-Adar, dan Preferential Attachment?

## Dataset

Data sekunder berupa jaringan rantai pasok industri manufaktur yang telah dianonimkan.

- `nodes_anon.csv`: 7.245 perusahaan
- `edges_anon.csv`: 43.926 hubungan pasokan berarah (43.922 setelah 4 self-loop dibuang)

Sumber: [Anon Network Repository](https://github.com/lx249/anon-network/tree/main/mim2025_network_challenge)

## Hasil Sementara

Perbandingan pada split yang sama di `04_gnn.ipynb` (70% train, 15% validasi, 15% test):

| Model | Test AUC | Test AP |
|---|---|---|
| Preferential Attachment (terarah) | 0,8789 | 0,8986 |
| GraphSAGE terarah, 2 lapis | 0,9815 | 0,9799 |

Baseline Common Neighbors, Jaccard, Adamic-Adar, dan Preferential Attachment juga dihitung di `03_split_fitur_baseline.ipynb`, tetapi memakai split 85/5/10. Angkanya belum bisa dibandingkan langsung dengan tabel di atas.

## Rencana Selanjutnya

- Menyamakan split antara baseline dan model GNN
- Ablation study dengan GCN dan GAT

## Cara Menjalankan

Buka notebook lewat tautan Colab di atas, lalu jalankan berurutan dari 01 sampai 05.

## Teknologi

Python, Google Colab, pandas, NumPy, NetworkX, PyTorch, Matplotlib

## Anggota Kelompok

| Nama | NIM | Peran |
|---|---|---|
| Geisya Yuni Maura | 23031554058 | Ketua |
| Tanti Ayu Hardiningtyas | 23031554002 | Anggota |
| Shellomitha Sulvana Dewi | 23031554096 | Anggota |
| Saira Nashwa Ramadhani | 23031554237 | Anggota |

# Analisis Struktur Jaringan Rantai Pasok Industri Manufaktur

**Proyek Graf Sains Data – Kelompok 6, Kelas 2023 C**  
S1 Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya

## Deskripsi Proyek

Proyek ini menganalisis jaringan rantai pasok industri manufaktur untuk dua hal: mencari perusahaan yang berpengaruh (PageRank) dan memprediksi hubungan pasokan antarperusahaan yang belum teramati (link prediction) dengan GraphSAGE. Hasil model dibandingkan dengan metode heuristik topologi.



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


## Anggota Kelompok

| Nama | NIM | Peran |
|---|---|---|
| Geisya Yuni Maura | 23031554058 | Ketua |
| Tanti Ayu Hardiningtyas | 23031554002 | Anggota |
| Shellomitha Sulvana Dewi | 23031554096 | Anggota |
| Saira Nashwa Ramadhani | 23031554237 | Anggota |

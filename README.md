# Analisis Struktur Jaringan Rantai Pasok Industri Manufaktur

**Proyek Graf Sains Data – Kelompok 6, Kelas 2023 C**  
S1 Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya

## Deskripsi Proyek
Proyek ini menganalisis jaringan rantai pasok industri manufaktur untuk dua fokus utama:
1. Mengidentifikasi perusahaan yang berpengaruh menggunakan **PageRank**.
2. Memprediksi hubungan pasokan antarperusahaan yang belum teramati (*link prediction*) menggunakan **GraphSAGE**, lalu membandingkannya dengan metode heuristik topologi.

## Pertanyaan Penelitian
Bagaimana kemampuan model GNN berbasis GraphSAGE dalam memprediksi hubungan pasokan antarperusahaan yang tidak teramati pada jaringan rantai pasok manufaktur anonim, dibandingkan dengan metode heuristik topologi seperti Common Neighbors, Jaccard, Adamic-Adar, dan Preferential Attachment?

## Dataset
Data sekunder berupa jaringan rantai pasok industri manufaktur yang telah dianonimkan. Berkas data berada di folder `dataset/`:
- `nodes_anon.csv`: 7.245 perusahaan
- `edges_anon.csv`: 43.926 hubungan pasokan berarah (43.922 setelah 4 *self-loop* dibuang)

Sumber: Anon Network Repository.

## Struktur Repositori
- `dataset/`: Data graf (`nodes_anon.csv`, `edges_anon.csv`)
- `docs/`: Dokumen pendukung (`Proposal_Proyek_Graf_Sains_...`, `GSD_Laporan_Kemajuan_kel_...`, `README.md`)
- `notebooks/`
  - `notebook_awal/`: Eksperimen awal (`Notebook_01_Validasi_EDA_...`, `03_split_fitur_baseline.ipynb`, `04_gnn.ipynb`, `README.md`)
  - `notebook_progress/`: Iterasi pengembangan (`Notebook_01_Validasi_EDA_...`, `04_GNN_revisi.ipynb`, `05_evaluasi_komunitas.ipynb`, `README.md`)
  - `notebook_setelah_revisi_UAS/`: Revisi pasca-UAS (`01_02_Validasi_EDA_Visualis...`, `03_split_fitur_baseline_revisi...`, `04_GNN_revisi_(setelah_uas)...`, `05_evaluasi_komunitas_abla...`)
  - `notebooks_final/`: Versi final (`Notebook_01_Validasi_EDA_...`, `03_split_fitur_baseline_final.i...`, `04_GNN_revisi.ipynb`, `05_evaluasi_komunitas_abla...`, `README.md`)

## Anggota Kelompok

| Nama | NIM | Peran |
| :--- | :--- | :--- |
| Geisya Yuni Maura | 23031554058 | Ketua |
| Tanti Ayu Hardiningtyas | 23031554002 | Anggota |
| Shellomitha Sulvana Dewi | 23031554096 | Anggota |
| Saira Nashwa Ramadhani | 23031554237 | Anggota |

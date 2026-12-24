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

| Nama | NIM | Peran | Kontribusi |
| :--- | :--- | :--- | :--- |
| Geisya Yuni Maura | 23031554058 | Ketua | • Notebook 01–02: validasi data, EDA graf, dan visualisasi jaringan<br>• Menjalankan ulang notebook 04 dari awal (run final) dan membagikan angkanya ke grup: epoch terbaik, jumlah parameter, AUC/AP validasi dan test, tabel baseline, skor arah<br>• Mengganti angka lama pada Hasil eksperimen laporan dan sel markdown notebook 04 dengan angka run final<br>• Menambahkan interpretasi 2–3 kalimat pada setiap tabel dan gambar EDA<br>• Mengganti "Kelompok 5" menjadi "Kelompok 6" di notebook 01–05<br>• Penggabungan akhir: menyatukan teks laporan, menyeragamkan gaya, dan mengecek penomoran<br>• Commit ke GitHub: notebook 01–02, hasil run final, dan commit akhir laporan serta repositori<br>• Pencarian dataset<br>• Penyusunan proposal proyek<br>• Penyusunan laporan progres proyek<br>• Penyusunan laporan akhir |
| Tanti Ayu Hardiningtyas | 23031554002 | Anggota | • Notebook 05: evaluasi, analisis komunitas Louvain, dan studi ablasi<br>• Menulis ulang Temuan Insight menjadi 8 poin dengan pola temuan, bukti, makna, dan batasan, masing-masing ditutup dengan implikasi untuk rantai pasok<br>• Memasukkan poin Louvain (dari hasil Saira) dan poin prediksi akhir test (dari hasil Shellomitha)<br>• Menulis bagian Keterbatasan<br>• Melengkapi Daftar Pustaka: menambah referensi yang dikutip di teks, melengkapi nama penulis, mencocokkan sitasi dengan daftar (dua arah), dan memeriksa DOI<br>• Commit ke GitHub: notebook 05 dan bagian laporan yang dikerjakan<br>• Pencarian dataset<br>• Penyusunan proposal proyek<br>• Penyusunan laporan proges proyek<br>• Penyusunan laporan akhir |
| Shellomitha Sulvana Dewi | 23031554096 | Anggota | • Notebook 03: pembagian data, rekayasa fitur, dan baseline heuristik<br>• Notebook 04: model GNN GraphSAGE terarah untuk link prediction<br>• Menambahkan sel prediksi akhir pada notebook 04: ambang dari validasi (F1 terbaik), confusion matrix, metrik, dan tabel contoh TP/FP/FN<br>• Menulis subbab "Prediksi akhir pada data test" beserta interpretasinya di laporan<br>• Menambahkan penjelasan Preferential Attachment (rumus skor) dan Average Precision (rumus AP) pada Metodologi, serta kalimat pengait "PA unggul karena…" dan "AP tinggi berarti…" pada Hasil eksperimen<br>• Commit ke GitHub: notebook 03–04 dan bagian laporan yang dikerjakan<br>• Pencarian dataset<br>• Penyusunan proposal proyek<br>• Penyusunan laporan progres proyek<br>• Penyusunan laporan akhir |
| Saira Nashwa Ramadhani | 23031554237 | Anggota | • Menambahkan analisis Louvain pada notebook 05: layout berbobot, warna delapan komunitas terbesar, heatmap komunitas × negara, dan tabel ringkasan komunitas<br>• Memverifikasi output Louvain dengan laporan (13 komunitas, modularity 0,533, NMI 0,334, 61,0% vs 12,4%)<br>• Menulis subbab "Visualisasi komunitas Louvain" dan menyerahkan angka serta kalimat inti ke Tanti<br>• Mengisi epoch terbaik dari run final<br>• Menulis paragraf interpretasi: tabel baseline vs GNN, tabel ablasi, uji arah, dan kurva latihan<br>• Perbaikan format: rujukan tabel dan penomoran gambar<br>• Commit ke GitHub: perubahan notebook 05, gambar dan tabel Louvain di folder outputs/, dan bagian laporan yang dikerjakan<br>• Pencarian dataset<br>• Penyusunan proposal proyek<br>• Penyusunan laporan progres proyek<br>• Penyusunan laporan akhir |

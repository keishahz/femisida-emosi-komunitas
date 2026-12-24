# Klasifikasi Emosi dan Deteksi Komunitas pada Diskursus Femisida Indonesia di Platform X

Kode tugas akhir S1 Sains Data, Fakultas Informatika, Universitas Telkom.

- **Judul:** Klasifikasi Emosi dan Deteksi Komunitas pada Diskursus Femisida Indonesia di Platform X Menggunakan IndoBERTweet dan Node2Vec
- **Penulis:** Keisha Hernantya Zahra
- **Pembimbing:** Dr. Fitriyani dan Dr. Fhira Nhita
- **Anotator kedua:** Stephani Maria Sianturi

## Gambaran penelitian

Penelitian ini memakai 10.323 cuitan berbahasa Indonesia dari Januari 2022 sampai Desember 2025. Setiap cuitan dilabeli manual oleh dua anotator. Ada dua analisis utama.

1. **Klasifikasi emosi.** IndoBERT dan IndoBERTweet dilatih untuk mengenali tujuh kelas emosi, yaitu *no emotion*, *anger*, *sadness*, *fear*, *surprise*, *love*, dan *joy*.
2. **Deteksi komunitas.** Jaringan *reply* antarakun diubah menjadi vektor dengan Node2Vec, lalu dikelompokkan dengan K-Means dan DBSCAN. Setelah itu, distribusi emosi dan akun berpengaruh di komunitas terbesar dianalisis.

## Daftar notebook

Jalankan sesuai urutan nomor.

| No. | Notebook | Isi |
|---|---|---|
| 01 | `01_scraping_kata_kunci_umum.ipynb` | Scraping dengan kata kunci umum |
| 02 | `02_scraping_kasus_2022_2023.ipynb` | Scraping dengan kata kunci kasus 2022–2023 |
| 03 | `03_penggabungan_data_kasus_2022_2023.ipynb` | Penambahan data kasus 2022–2023 |
| 04 | `04_preprocessing_dataset_7_kelas.ipynb` | Normalisasi kata tidak baku, penghapusan duplikat, dan dataset tujuh kelas |
| 05 | `05_analisis_data_eksploratif.ipynb` | Analisis data eksploratif |
| 06 | `06_klasifikasi_emosi_indobert_indobertweet.ipynb` | Fine-tuning, evaluasi, dan uji signifikansi |
| 07 | `07_pemeriksaan_kebocoran_data.ipynb` | Pemeriksaan kebocoran data |
| 08 | `08_deteksi_komunitas_node2vec.ipynb` | Jaringan reply, Node2Vec, K-Means, DBSCAN, uji binomial, dan PageRank |

Pelabelan, perhitungan Cohen's kappa, dan penyusunan dataset gabungan dikerjakan bersama anotator kedua di notebook terpisah.

## Hasil utama

| Model | Akurasi | F1-macro |
|---|---|---|
| IndoBERT | 0,872 | 0,645 |
| **IndoBERTweet** | **0,889** | **0,680** |

Nilai di atas adalah rata-rata dari tiga *seed*. Jaringan *reply* terdiri atas 1.515 akun dan 936 sisi.

## Cara menjalankan

1. Buka notebook di Google Colab.
2. Untuk notebook 06, pilih *Runtime*, lalu *Change runtime type*, lalu GPU T4.
3. Sesuaikan lokasi file di sel awal dengan folder di Google Drive.
4. Jalankan sel dari atas ke bawah.

Notebook scraping membutuhkan `auth_token` akun X milik sendiri. Token diganti dengan `XXX` di repositori ini.

## Data

File `label_femisida.csv` memuat ID cuitan dan labelnya untuk 10.323 cuitan.

| Kolom | Isi |
|---|---|
| `tweet_id` | ID cuitan di X |
| `label_kei` | Label dari anotator pertama |
| `label_tep` | Label dari anotator kedua |
| `label_final` | Label akhir setelah diskusi |

Teks cuitan dan nama akun tidak disertakan untuk menjaga privasi pengguna X. Output notebook juga dikosongkan karena alasan yang sama. Kolom `tweet_id` perlu dibaca sebagai teks, misalnya `pd.read_csv('label_femisida.csv', dtype=str)`.

## Sumber yang dipakai

- [tweet-harvest](https://www.npmjs.com/package/tweet-harvest)
- [Colloquial Indonesian Lexicon](https://github.com/nasalsabila/kamus-alay)
- [IndoBERT](https://huggingface.co/indobenchmark/indobert-base-p2)
- [IndoBERTweet](https://huggingface.co/indolem/indobertweet-base-uncased)

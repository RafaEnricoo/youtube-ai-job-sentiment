# Sikap Publik terhadap AI yang Menggantikan Pekerjaan

**Public Attitudes Toward AI Replacing Jobs: Sentiment Analysis of YouTube Comments**

Proyek mata kuliah **Data Mining**, D4 Teknologi Rekayasa Komputer, **Politeknik Negeri Semarang** (Kelompok 9, TI-3C). Kami mengumpulkan komentar YouTube berbahasa Indonesia dan Inggris tentang AI dan pekerjaan, memberi label sikap, lalu membandingkan berbagai model klasifikasi untuk mendeteksi sikap publik secara otomatis. Hasilnya ditulis menjadi artikel jurnal.

![Pipeline penelitian: pengumpulan data, persiapan, pelabelan, ekstraksi fitur, pemodelan, evaluasi](pipeline_ml.png)

## Pertanyaan Penelitian

1. Bagaimana sebaran sikap publik (positif, negatif, perlu ditinjau) terhadap isu AI yang menggantikan pekerjaan di komentar YouTube?
2. Kombinasi fitur dan algoritma mana yang paling seimbang antara performa, *good fit*, dan *robustness* untuk mendeteksi sikap tersebut secara otomatis?

## Hasil Utama

| | |
|---|---|
| Komentar terkumpul | 4.458 dari 6 video (2 Indonesia, 4 Inggris) |
| Setelah dibersihkan | 3.935 komentar |
| Pelabelan | 449 oleh manusia, 3.486 oleh Claude Opus 5.5 |
| Model dibandingkan | 9 kombinasi fitur dan algoritma + 4 ensemble, lalu embedding berbasis LLM |
| **Model akhir** | **SVM linear + Qwen3-Embedding-4B** |
| Macro-F1 data uji | **0,718** (akurasi 0,770) |
| Komentar dari video baru | macro-F1 sekitar 0,656 |
| Stabilitas (30 split) | 0,726 ± 0,016 |

**Temuan kunci:** dari komentar yang bersikap jelas, **58,9% khawatir atau menolak** AI yang menggantikan pekerjaan, dan 41,1% optimis. Pilihan **representasi teks** (embedding) ternyata lebih berpengaruh daripada pilihan algoritmanya.

Pembahasan lengkap ada di [`youtube_comment_sentiment/README.md`](youtube_comment_sentiment/README.md).

## Alur Proyek

| Tahap | Folder | Notebook |
|---|---|---|
| 1. Persiapan data, EDA, dan pelabelan | [`Data_Preparation/`](youtube_comment_sentiment/Data_Preparation/) | `data_preparation_labeling.ipynb` |
| 2. Ekstraksi fitur, pemodelan, perbandingan, dan evaluasi | [`Classification/`](youtube_comment_sentiment/Classification/) | `classification_modeling.ipynb` |

Semua model dibandingkan secara adil: **5-fold CV yang sama**, kelas diseimbangkan (class weight, SMOTE, atau bobot di *loss*), dan TF-IDF serta SMOTE ada di dalam *pipeline* supaya tidak ada kebocoran data.

## Struktur Repositori

```
├── datasets/                      # data mentah, hasil pelabelan, skrip scraping
│   ├── scrape_youtube_comments.py
│   ├── youtube_comments.csv
│   └── youtube_comments_label_final.csv
├── youtube_comment_sentiment/
│   ├── Data_Preparation/          # pembersihan, EDA, pelabelan
│   └── Classification/            # pemodelan dan evaluasi
└── pipeline_ml.png
```

## Cara Menjalankan

1. Buka notebook di **Google Colab**.
2. `data_preparation_labeling.ipynb` bisa dijalankan tanpa GPU.
3. `classification_modeling.ipynb` butuh **GPU** (fine-tuning dan embedding), dan hasilnya disimpan ke Google Drive.
4. Dataset dibaca langsung dari folder [`datasets/`](datasets/) di GitHub, jadi tidak perlu upload file.

## Data dan Privasi

- Data berupa **komentar publik YouTube**, diambil dengan [`datasets/scrape_youtube_comments.py`](datasets/scrape_youtube_comments.py).
- Nama akun penulis komentar sudah **diganti kode**. Data hanya dipakai untuk keperluan penelitian.

## Tim

| Nama | NIM |
|---|---|
| Muhammad Rafa Enrico | 4.33.24.2.15 |
| Roihan Saputra | 4.33.24.2.20 |

**Dosen pembimbing:** Dr. Sukamto, S.Kom., M.T.

## Lisensi

[MIT](LICENSE)

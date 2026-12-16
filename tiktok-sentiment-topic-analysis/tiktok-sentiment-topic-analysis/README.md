# Analisis Sentimen dan Topik Komentar TikTok BKKBN Jawa Timur

Proyek analitik media sosial pada 8 video edukasi kehamilan dan reproduksi (program DIAGNOSA Episode 8), untuk memahami respons dan kebutuhan informasi audiens.

## Hasil utama
- **769 komentar** dianalisis; tiga video teratas menyumbang 72% komentar.
- **Jenis komentar teks:** pengalaman 61,9%, pertanyaan 25,8%, apresiasi 7,6%, lainnya 4,7%.
- **Model jenis komentar:** TF-IDF + Logistic Regression, Macro-F1 0,71.
- **Model sentimen:** TF-IDF + Complement Naive Bayes, Macro-F1 0,62.
- **45% komentar bertanggal** muncul lebih dari 90 hari setelah video diunggah.
- **126 komentar** masuk daftar tindak lanjut (44 prioritas tinggi).

![Volume komentar per video](images/01_volume_per_video.png)
![Perbandingan model](images/04_perbandingan_model.png)
![Topik](images/07_topik.png)
![Jaringan kata](images/09_jaringan_kata.png)

## Alur dan alat
Preprocessing (Sastrawi, normalisasi slang), klasifikasi teks (scikit-learn), topic modeling (NMF dan LDA), analisis jaringan (NetworkX), uji statistik (SciPy).

## Data
Data komentar tidak disertakan. Untuk menjalankan notebook (Google Colab), siapkan berkas **.xlsx**:

| Berkas | Kolom wajib |
|---|---|
| Komentar bersih | `record_id`, `video_id`, `comment_text_clean`, `comment_created_date`, `video_upload_date` |
| Gold standard | `record_id`, `intent_final`, `sentimen_final`, `risiko_final` |
| Metadata video (opsional) | `video_id`, `caption`, `tanggal_upload`, `url_video` |

## Keterbatasan
Satu platform, pelabelan manual, tanpa data views dan likes. Performa model sentimen masih sedang.

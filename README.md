# Dashboard Haoxing Mandarin Center (Data Science)

Dashboard analisis data akademik, administrasi, dan keuangan untuk **Haoxing Mandarin Center Pare**, dibangun menggunakan Streamlit. Pengguna utama dashboard ini adalah admin dan pemilik lembaga.

- **Aplikasi online:** [Dashboard Streamlit](https://dashboard-haoxing-mandarin-center.streamlit.app/)
- **Repositori Data Science:** [GitHub](https://github.com/A26-CS063/Data-Science)
- **Repositori Haoxing Mandarin Center - DS:** [GitHub](https://github.com/A26-CS063/haoxing-mandarin-center-ds)
- **Notebook analisis:** [Google Colab](https://colab.research.google.com/drive/13f-gYuZN4Sm7oTiFBUwoP64yAI4fAA_J#scrollTo=Rb8fIn8kYNI_)
- **Kamus data:** [Google Sheets](https://docs.google.com/spreadsheets/d/1r9g6FWDbgGilBen2B8PwwcmvUdcF58rU/edit?gid=807573562#gid=807573562)
  
> **Catatan penting:** Seluruh data pada proyek ini merupakan **data dummy buatan tim** (kolom `label_data` = `DUMMY`). Hasil analisis belum menggambarkan kondisi operasional Haoxing yang sebenarnya.

## Daftar Isi

1. [Masalah dan Pertanyaan Bisnis](#1-masalah-dan-pertanyaan-bisnis)
2. [Data yang Digunakan](#2-data-yang-digunakan)
3. [Pembersihan Data](#3-pembersihan-data)
4. [Temuan Analisis](#4-temuan-analisis)
5. [Fitur Dashboard dan Cara Menggunakannya](#5-fitur-dashboard-dan-cara-menggunakannya)
6. [Menjalankan dan Deploy](#6-menjalankan-dan-deploy)
7. [Pengujian](#7-pengujian)
8. [Struktur Repositori](#8-struktur-repositori)
9. [Keterbatasan dan Rencana Lanjutan](#9-keterbatasan-dan-rencana-lanjutan)

## 1. Masalah dan Pertanyaan Bisnis

Haoxing mencatat pendaftaran, hasil pre-test, pembayaran, dan keuangan secara manual melalui buku fisik dan buku kas. Akibatnya, data sulit dianalisis, terdapat siswa yang membatalkan pendaftaran, dan muncul permintaan refund akibat ketidaksesuaian level meskipun kebijakan lembaga tidak memperbolehkan refund.

Dashboard ini dikembangkan untuk membantu pengelola memantau data operasional melalui visualisasi yang lebih terstruktur. Dashboard menjawab lima pertanyaan bisnis, kemudian ditambahkan laporan keuangan bulanan atas permintaan Haoxing.

| No. | Pertanyaan | Halaman |
|---|---|---|
| 1 | Bagaimana gambaran status pendaftaran siswa? | Pendaftaran Siswa |
| 2 | Apa faktor penyebab pembatalan dan refund? | Analisis Pembatalan |
| 3 | Pada tahap apa pembatalan paling sering terjadi? | Analisis Pembatalan |
| 4 | Apakah skor penilaian berhubungan dengan kesesuaian level? | Evaluasi Akademik |
| 5 | Bagaimana status pembayaran pada tiap status pendaftaran? | Administrasi Pembayaran |
| Tambahan | Berapa pemasukan, pengeluaran, dan laba bersih per bulan? | Keuangan Bulanan |

## 2. Data yang Digunakan

| Item | Keterangan |
|---|---|
| Jenis data | Data dummy/sintetis yang dibuat oleh tim Data Science menggunakan Python. |
| Isi | Terdiri atas 16 tabel, antara lain `registrations`, `students`, `status_history`, `refunds`, `assessments`, `payments`, `registration_payment_summary`, `ledger`, dan `reviews`. |
| Periode | Data pendaftaran mencakup 17 Mei sampai 18 November 2026, dengan 1.467 registrasi setelah pembersihan. |
| Data pribadi | Nama dan kontak siswa merupakan data fiktif. Ekspor "Unduh data bersih" dari dashboard tidak menyertakan nama, kontak, dan email. |
| Kamus data | Terdiri atas 145 kolom dalam 16 tabel, serta daftar aturan pembersihan data. |

Dataset, script pengolahan data, notebook, dan kebutuhan pendukung Data Science lainnya tersedia pada https://github.com/A26-CS063/Data-Science

Tabel `assessments` yang memuat enam skor rubrik dengan rentang 0 sampai 100, `level_diminta`, dan `level_final_laoshi` juga menjadi sumber data untuk model rekomendasi level yang dikembangkan oleh tim Gen AI.

## 3. Pembersihan Data

Pembersihan data dilakukan menggunakan `Cleaning.py` dan berjalan **otomatis saat data diunggah**, sehingga admin dapat mengunggah data mentah. Ringkasan aturan pembersihan yang diterapkan adalah sebagai berikut.

| Masalah pada Data Mentah | Penanganan |
|---|---|
| Format uang (`Rp150.000`, `500.000,00`) | Diubah menjadi angka. |
| Tanggal dengan tiga format | Distandarkan; format `dd/mm/yyyy` dibaca dengan urutan hari terlebih dahulu. |
| Label tidak seragam (`cancel`, `dibatalkan`, `lulus`, `daring`, `TF`, `IN`, `POS`) | Diseragamkan melalui kamus sinonim, misalnya `cancel` menjadi `batal`. |
| Boolean bertipe teks, usia, dan rating tidak wajar | Boolean diubah menjadi benar/salah; nilai di luar rentang dikosongkan. |
| Penilaian: skor di luar 0 sampai 100, level tidak valid, dan duplikat | Nilai tidak valid dikosongkan dan diberi `flag_data`; level diseragamkan menjadi `Shuo 1` sampai `Shuo 5`; duplikat dipertahankan berdasarkan data terbaru; skor total dihitung ulang dengan bobot 20/20/20/20/10/10. |
| ID ganda dan sel kosong | ID ganda dihapus dan sel kosong diubah menjadi NaN. |
| Registrasi tanpa ringkasan pembayaran | Dikeluarkan apabila cakupan ringkasan pembayaran mencapai minimal 90% dari seluruh registrasi. |

Hasil pembersihan setiap tabel, meliputi jumlah baris awal, jumlah baris akhir, dan catatan perubahan, ditampilkan pada halaman **Dashboard Utama**, bagian "Laporan kualitas data". Aturan lengkap dapat dilihat pada sheet "Aturan Cleaning" di kamus data.

> Kamus sinonim label, misalnya `lulus` dianggap `selesai`, merupakan asumsi tim dan dapat diubah pada `Cleaning.py`.

## 4. Temuan Analisis

Seluruh angka berikut berasal dari data dummy dan telah dicocokkan dengan notebook serta perhitungan terpisah.

- **Status pendaftaran:** Dari 1.467 registrasi, terdapat 198 registrasi (13,5%) yang berstatus batal.
- **Penyebab pembatalan:** Biaya sebanyak 62 kasus (31,3%), jadwal bentrok 57 kasus (28,8%), level tidak sesuai 51 kasus (25,8%), dan alasan lainnya 28 kasus (14,1%).
- **Tahap pembatalan:** Sebanyak 140 kasus (70,7%) terjadi sebelum kelas dimulai, sedangkan 58 kasus (29,3%) terjadi saat program berjalan.
- **Refund:** Terdapat 49 pengajuan refund. Alasan terbanyak adalah level tidak sesuai (38,8%), diikuti jadwal tidak cocok (26,5%).
- **Skor dan level:** Pada pre-test, siswa dengan level yang sesuai memiliki rata-rata skor 81,6, sedangkan siswa yang levelnya disesuaikan pengajar memiliki rata-rata 59,8. Pada nilai akhir kelas, kelompok yang levelnya disesuaikan justru memiliki median lebih tinggi, yaitu 73,60 dibandingkan 59,15.
- **Pembayaran:** Sebanyak 1.236 registrasi (84,25%) berstatus lunas dan 231 registrasi (15,75%) belum lunas. Registrasi yang belum lunas terkonsentrasi pada status calon, terdaftar, dan batal.
- **Keuangan (17 Mei sampai 18 November 2026):** Pemasukan sebesar Rp967.000.000, pengeluaran Rp519.350.000, dan laba bersih Rp447.650.000. Gaji pengajar mencakup 86,9% dari total pengeluaran.

**Rekomendasi:** Memperkuat pelaksanaan pre-test sebelum pelunasan, menyediakan skema cicilan, mempublikasikan jadwal lebih awal, melakukan penagihan berkala, dan menetapkan batas waktu pembayaran.

**Pemeriksaan ketepatan:** Jumlah per status, alasan, tahap pembatalan, dan total jurnal telah dicocokkan dengan penjumlahan langsung dari data. Total pembayaran per registrasi sesuai dengan ringkasan pada 1.457 dari 1.467 registrasi. Sepuluh selisih lainnya dicatat sebagai temuan kualitas data.

Detail analisis dapat dilihat pada [Google Colab](https://colab.research.google.com/drive/13f-gYuZN4Sm7oTiFBUwoP64yAI4fAA_J#scrollTo=Rb8fIn8kYNI_)

## 5. Fitur Dashboard dan Cara Menggunakannya

Dashboard terdiri atas enam halaman utama:

1. **Dashboard Utama:** Menampilkan indikator utama dan sorotan temuan analisis.
2. **Pendaftaran Siswa:** Menampilkan gambaran data dan status pendaftaran.
3. **Analisis Pembatalan:** Menampilkan faktor penyebab dan tahap pembatalan serta informasi refund.
4. **Evaluasi Akademik:** Menampilkan hasil penilaian dengan filter jenis penilaian.
5. **Administrasi Pembayaran:** Menampilkan informasi status pembayaran siswa.
6. **Keuangan Bulanan:** Menampilkan laporan pemasukan, pengeluaran, dan laba bersih dengan filter rentang bulan serta fitur unduh CSV.

### Langkah Penggunaan

1. Buka aplikasi dashboard. Sebelum data dimasukkan, dashboard menampilkan kartu **"Silakan input data"**.
2. Pada sidebar, buka menu **Perbarui Data**, kemudian unggah file dalam format **ZIP, Excel (.xlsx), atau CSV**.
   - **ZIP:** Berisi satu file CSV untuk setiap tabel, baik data mentah maupun data bersih.
   - **Excel:** Berisi satu sheet untuk setiap tabel dengan nama sheet sesuai nama tabel.
   - **CSV:** Berupa satu file untuk setiap tabel. Nama file boleh bebas selama memuat nama tabelnya. Contohnya, `laporan-ledger-all.csv` dikenali sebagai `ledger`. Nama kolom berbahasa Inggris dari sistem web juga diseragamkan otomatis untuk tabel `ledger` dan `payments`.
3. Data akan dibersihkan secara otomatis. Setelah itu, pilih halaman yang ingin dilihat melalui menu **Pilih Halaman**.
4. Klik **Unduh data bersih (ZIP)** untuk menyimpan hasil pembersihan, atau **Unduh laporan bulanan (CSV)** pada halaman Keuangan Bulanan.

### Arti Pesan yang Mungkin Muncul

| Pesan | Artinya |
|---|---|
| Catatan data | Ada tabel atau kolom yang belum tersedia atau kosong. Angkanya ditampilkan sebagai 0 dan dashboard tetap berjalan. |
| Laporan kualitas data | Menampilkan perubahan yang dilakukan selama pembersihan, seperti penghapusan duplikat dan penyeragaman label. |
| Pembayaran belum tercatat di jurnal | Ada pembayaran pada tabel pembayaran yang belum tercatat dalam jurnal keuangan sehingga belum masuk perhitungan pemasukan. |
| Catatan bulan belum lengkap | Data bulan terakhir belum mencakup satu bulan penuh sehingga angkanya belum lengkap. |

**Tabel yang digunakan:** `registrations`, `status_history`, `refunds`, `assessments`, `registration_payment_summary`, `ledger`, `payments`, dan `reviews`. Tabel yang tidak tersedia akan dianggap kosong dan nilainya ditampilkan sebagai 0.

### Tampilan Dashboard

Dashboard analisis Haoxing Mandarin Center memiliki enam halaman utama sebagaimana dijelaskan sebelumnya. Dokumentasi tampilan setiap halaman dapat dilihat pada [Repositori Data Science](https://github.com/A26-CS063/haoxing-mandarin-center-ds/commit/b6a3634cfb4ed0ae1d3cd99585600f0fa073cfae)

*Catatan: Seluruh tangkapan layar menggunakan data dummy yang dibuat oleh tim Data Science untuk keperluan pengujian dan demonstrasi dashboard.*

## 6. Menjalankan dan Deploy

### Menjalankan di Komputer

Pastikan Python telah terpasang, kemudian jalankan perintah berikut pada terminal di dalam folder repositori dashboard.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
streamlit run DASHBOARD.py
```

Untuk pengguna Mac/Linux, perintah aktivasi lingkungan virtual adalah:

```bash
source .venv/bin/activate
```

### Deploy ke Streamlit Community Cloud

1. Pastikan `requirements.txt` memuat paket yang dibutuhkan, seperti `streamlit`, `pandas`, `numpy`, `plotly`, dan `openpyxl`.
2. Buka https://share.streamlit.io, kemudian pilih repositori dashboard, branch `main`, dan isi **Main file path** dengan `DASHBOARD.py`.
3. Jika repositori bersifat private, berikan akses kepada Streamlit melalui pengaturan akun.
4. Lakukan deploy dan pastikan aplikasi dapat dibuka dengan baik.

### Pengaturan pada `DASHBOARD.py` dan `Cleaning.py`

| Pengaturan | Fungsi |
|---|---|
| `GUNAKAN_DATA_BAWAAN` | `False` (default): dashboard menunggu unggahan data. `True`: memuat data bawaan untuk keperluan demo jika file data tersedia pada lokasi yang dikonfigurasi. |
| `LOGO_MODE`, `LOGO_DI_BANNER` | Mengatur tampilan logo pada sidebar dan banner menggunakan `logo.png` atau `icon.png`. |
| `DROP_REG_TANPA_RINGKASAN`, `MIN_CAKUPAN_RINGKASAN` | Mengatur ketentuan pengeluaran registrasi tanpa ringkasan pembayaran. |

## 7. Pengujian

| Skenario | Hasil yang Diharapkan | Hasil |
|---|---|---|
| Unggah data mentah lengkap (16 tabel) | Angka sesuai dengan notebook: 1.467 registrasi, 198 batal, 49 refund, dan 1.236 lunas. | Lulus |
| Data tidak seragam (label, Rupiah, tanggal) | Data dibersihkan otomatis dan perubahan tercatat dalam laporan kualitas data. | Lulus |
| Tabel kosong atau belum tersedia, misalnya tabel refund | Dashboard tetap tampil, nilai menjadi 0, dan catatan ditampilkan. | Lulus pada uji skrip (19 skenario di 6 halaman). |
| Unggah CSV jurnal keuangan dari sistem web | Halaman Keuangan Bulanan menampilkan data transaksi. | Lulus pada pengujian dengan file asli (1.931 transaksi). |
| Unduh data bersih | Nama, kontak, dan email tidak ikut disertakan. | Lulus |
| Belum ada data yang diunggah | Dashboard menampilkan kartu "Silakan input data" tanpa analisis. | Lulus |

Perbaikan yang dilakukan berdasarkan hasil pengujian meliputi penanganan pembagian dengan nol saat tabel kosong, perbaikan pembacaan tanggal `dd/mm/yyyy` yang sebelumnya tertukar antara bulan dan hari, serta penyesuaian pembacaan file unduhan dari web yang memiliki nama file dan kolom berbahasa Inggris.

## 8. Struktur Repositori

Repositori ini berisi file utama untuk menjalankan aplikasi dashboard.

```text
.
├── DASHBOARD.py          # Aplikasi Streamlit dan halaman dashboard
├── Cleaning.py           # Pembersihan data otomatis
├── requirements.txt      # Daftar paket Python yang dibutuhkan
├── logo.png              # Logo Haoxing
├── icon.png              # Ikon tab browser
└── secrets.toml.example  # Contoh pengaturan sinkronisasi web
```

Dataset, notebook, script pendukung, dan kebutuhan Data Science lainnya disimpan secara terpisah pada [Repositori Data Science](https://github.com/A26-CS063/haoxing-mandarin-center-ds).

## 9. Keterbatasan dan Rencana Lanjutan

### Keterbatasan

- **Data dummy:** Hasil analisis belum menggambarkan kondisi usaha sebenarnya. Skala data, sekitar 220 sampai 280 registrasi per bulan, lebih besar daripada kondisi Haoxing yang memiliki sekitar 100 siswa per bulan.
- **Pembaruan data masih manual:** Admin perlu mengunduh data dari sistem web kemudian mengunggahnya ke dashboard. Saat ini, baru jurnal keuangan yang dapat diunduh dari web, sedangkan tabel lainnya masih perlu dikembangkan.
- **Aturan sinonim label:** Penyeragaman label masih menggunakan asumsi tim dan perlu dikonfirmasi oleh pihak Haoxing.
- **Nominal refund:** Nominal pengembalian dana belum tersedia dalam data sehingga refund belum dihitung sebagai pengeluaran.
- **Dampak bisnis:** Dampak penggunaan dashboard, misalnya penghematan waktu administrasi, belum diukur pada operasional Haoxing.

### Rencana Lanjutan

Pengembangan selanjutnya diarahkan pada sinkronisasi otomatis dengan data pada sistem web melalui endpoint dari tim Full-stack. Sisi dashboard telah disiapkan untuk mendukung proses tersebut melalui konfigurasi pada `secrets.toml.example` dan akan diaktifkan setelah demonstrasi kepada pihak UMKM.

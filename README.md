# Aalisis Data Statistik_Kelompok 4_RB_2026
Tugas Besar ADS Kelompok 4 Kelas RB 2026

# Identifikasi Komponen Evaluasi Determinan Nilai Akhir Mahasiswa ADS

Tugas Besar Analisis Data Statistika (ADS): eksplorasi deskriptif, pemodelan **Regresi Linear Berganda (OLS)**, dan uji diagnostik residual menggunakan bahasa R untuk mengidentifikasi komponen evaluasi determinan `Nilai Akhir` pada studi kasus $n = 125$ mahasiswa.

---

## Latar Belakang

Penilaian mata kuliah Analisis Data Statistika (ADS) terdiri dari delapan komponen evaluasi yang mencakup aspek teori, praktik, tugas individu, dan kerja kelompok. Diperlukan analisis statistik untuk mengidentifikasi faktor penentu `Nilai Akhir` mahasiswa berdasarkan empat komponen evaluasi terpilih (`Praktik`, `Tes Lisan`, `Laporan Proyek`, dan `Presentasi`).

**Rumusan Masalah:**
- Bagaimana pengaruh dan hubungan keempat komponen evaluasi terpilih terhadap Nilai Akhir mahasiswa ADS?
- Komponen evaluasi manakah yang paling berpengaruh dominan terhadap Nilai Akhir?
- Seberapa besar kemampuan model regresi linear berganda dalam menjelaskan variasi Nilai Akhir mahasiswa ADS?

**Tujuan Penelitian:**
1. Menganalisis pengaruh simultan dan parsial keempat komponen evaluasi terpilih terhadap Nilai Akhir mahasiswa ADS.
2. Mengidentifikasi komponen evaluasi yang paling dominan dalam memengaruhi Nilai Akhir.
3. Membentuk model regresi linear berganda dan mengevaluasi kemampuannya ($R^2$) dalam memprediksi Nilai Akhir.

---

## Dataset

Dataset yang digunakan adalah `Dataset Tugas Besar ADS - Nilai ADS Lengkap.csv` yang memuat catatan penilaian untuk **125 mahasiswa** ($n = 125$).

| Nama File | Keterangan |
| :--- | :--- |
| `Dataset Tugas Besar ADS - Nilai ADS Lengkap.csv` | Dataset utama berisi nilai komponen evaluasi dan Nilai Akhir ($n = 125$) |
| `Poster_ADS_4_RB_2026.png` | Poster visualisasi dan ringkasan hasil analisis Tugas Besar ADS |
| `codeR_4_RB.Rmd` | Skrip analisis statistik dan visualisasi di R Markdown |

**Variabel Utama yang Dianalisis:**

| Variabel | Keterangan Komponen Penilaian | Peran dalam Analisis |
| :--- | :--- | :--- |
| `Praktik` ($X_1$) | Observasi (Praktik) | Prediktor (variabel bebas) |
| `Tes_Lisan` ($X_2$) | Tes Lisan (Tugas Kelompok) | Prediktor (variabel bebas) |
| `Laporan_Proyek` ($X_3$) | Laporan Hasil Proyek | Prediktor (variabel bebas) |
| `Presentasi` ($X_4$) | Unjuk Kerja (Presentasi) | Prediktor (variabel bebas) |
| `Nilai_Akhir` ($Y$) | Nilai Akhir Mahasiswa ADS | Respons (variabel terikat) |

*(Catatan: Kolom identitas `NIM` dan `Nama` dihapus pada tahap pembersihan data).*

---

## Metodologi

1. **Pembersihan Data:** Menghapus kolom identitas (`NIM`, `Nama`), menyeragamkan nama variabel, dan menyiapkan empat komponen evaluasi terpilih.
2. **Statistika Deskriptif:** Menghitung ukuran pemusatan dan penyebaran ($n$, Mean, Median, Min, Max, dan Varians) serta membuat *box plot* gabungan sebaran dan pencilan komponen penilaian.
3. **Pemodelan Regresi Linear Berganda (OLS):** Memodelkan keempat komponen evaluasi secara simultan terhadap `Nilai_Akhir`:
   $$\hat{Y} = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + \beta_3 X_3 + \beta_4 X_4$$
4. **Uji Signifikansi & Diagnostik Residual:** Melakukan uji simultan (ANOVA / uji $F$), uji parsial (uji $t$) pada $\alpha = 0,05$, serta uji asumsi residual (Shapiro-Wilk untuk normalitas, Breusch-Pagan untuk homoskedastisitas, dan Durbin-Watson untuk independensi) beserta visualisasi `ggplot2`.

---

## Hasil Utama

### 1. Statistika Deskriptif ($n = 125$)

| Variabel | $n$ | Mean | Median | Min | Max | Varians |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Praktik ($X_1$) | 125 | 88,512 | 89,00 | 0 | 95,0 | 81,962 |
| Tes Lisan ($X_2$) | 125 | 69,600 | 75,00 | 0 | 75,0 | 378,871 |
| Laporan Proyek ($X_3$) | 125 | 77,256 | 73,00 | 0 | 94,0 | 115,982 |
| Presentasi ($X_4$) | 125 | 72,496 | 74,00 | 0 | 75,0 | 46,010 |
| Nilai Akhir ($Y$) | 125 | 63,410 | 65,35 | 15 | 81,1 | 89,806 |

### 2. Hasil Estimasi Regresi Linear Berganda & Uji Hipotesis ($\alpha = 0,05$)

Persamaan regresi yang terbentuk:
$$\hat{Y} = -2,0548 + 0,3816 X_1 + 0,2351 X_2 - 0,1982 X_3 + 0,4226 X_4$$

| Variabel | Koefisien ($\hat{\beta}$) | Std. Error | $t_{\text{hitung}}$ | $p\text{-value}$ | Keputusan ($\alpha = 0,05$) |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Intersep ($\hat{\beta}_0$) | -2,0548 | 6,8071 | -0,302 | 0,7633 | Tidak Signifikan (Gagal Tolak $H_0$) |
| Praktik ($X_1$) | 0,3816 | 0,1195 | 3,194 | 0,0018 | Signifikan (Tolak $H_0$) |
| Tes Lisan ($X_2$) | 0,2351 | 0,0307 | 7,653 | $5,47 \times 10^{-12}$ | Signifikan (Tolak $H_0$) |
| Laporan Proyek ($X_3$) | -0,1982 | 0,0895 | -2,214 | 0,0287 | Signifikan (Tolak $H_0$) |
| Presentasi ($X_4$) | 0,4226 | 0,2135 | 1,979 | 0,0501 | Tidak Signifikan (Gagal Tolak $H_0$) |

- **Uji Serentak (ANOVA):** $F = 35,610$ ($p = 1,36 \times 10^{-19} < 0,05$) — **Tolak $H_0$**, keempat komponen evaluasi berpengaruh signifikan secara simultan terhadap `Nilai_Akhir`.
- **Koefisien Determinasi:** $R^2 = 54,28\%$ dan **Adjusted $R^2 = 52,75\%$**.

### 3. Uji Asumsi Residual ($\alpha = 0,05$)

- **Normalitas (Shapiro-Wilk):** $p = 0,2660 > 0,05$ — **Gagal Tolak $H_0$** (residual berdistribusi normal).
- **Homoskedastisitas (Breusch-Pagan):** $p = 0,0931 > 0,05$ — **Gagal Tolak $H_0$** (varians residual konstan / homoskedastis).
- **Independensi (Durbin-Watson):** statistik $DW = 2,0477$ — tidak terdapat indikasi autokorelasi kuat (residual independen).

---

## Kesimpulan & Rekomendasi

- **Pengaruh Simultan & Parsial:** Keempat komponen evaluasi berpengaruh signifikan secara simultan terhadap Nilai Akhir ($p = 1,36 \times 10^{-19}$); secara parsial **Praktik** dan **Tes Lisan** berpengaruh positif signifikan, **Laporan Proyek** negatif signifikan, sedangkan **Presentasi** tidak signifikan ($p = 0,0501$).
- **Determinan Dominan:** **Tes Lisan** menjadi komponen paling dominan ($t = 7,653$; $p = 5,47 \times 10^{-12}$), diikuti **Praktik** ($\hat{\beta} = 0,3816$).
- **Kualitas Model:** Model regresi memenuhi seluruh asumsi klasik (normal, homoskedastis, independen) dan mampu menjelaskan **54,28%** variasi Nilai Akhir ($R^2 = 54,28\%$; Adj. $R^2 = 52,75\%$).
- **Rekomendasi:** Penguatan persiapan UAS, pemantauan kedisiplinan pengumpulan tugas individu, serta evaluasi rubrik penilaian agar selaras dengan capaian akhir mahasiswa.

---

## 📁 Struktur Repositori

```text
.
├── README.md
├── codeR_4_RB.Rmd
├── Dataset Tugas Besar ADS - Nilai ADS Lengkap.csv
└── Poster_ADS_4_RB_2026.png
```

---

## 🚀 Cara Menjalankan

### Prasyarat

- [R](https://cran.r-project.org/) ($\ge 4.0$)
- [RStudio](https://posit.co/download/rstudio-desktop/) (disarankan)
- Instal paket R yang diperlukan:

```r
install.packages(c("readr", "readxl", "dplyr", "tidyr", "lmtest", "ggplot2", "tibble", "gridExtra", "rmarkdown"))
```

### Langkah Menjalankan

1. Clone repositori ini:
```bash
git clone [https://github.com/](https://github.com/)<username>/ADS_4_RB_2026.git
cd ADS_4_RB_2026
```

2. Buka file `codeR_4_RB.Rmd` di RStudio.
3. Sesuaikan path file dataset pada fungsi `read_csv(...)` dengan lokasi file CSV di perangkatmu.
4. Klik tombol **Knit** di RStudio atau jalankan:
```r
rmarkdown::render("codeR_4_RB.Rmd")
```

---

## Teknologi

- **R & R Markdown**
- **tidyverse** (`dplyr`, `tidyr`, `ggplot2`, `tibble`, `readr`) — manipulasi data & visualisasi
- **lmtest** — uji Breusch-Pagan dan Durbin-Watson
- **gridExtra** — tata letak tabel ringkasan statistik

---

## 👥 Anggota Kelompok 4 (Kelas RB)

| Nama | NIM |
| :--- | :--- |
| Anindya Chesta Vania | 125450003 |
| Astrit Aisya Rahmi | 125450036 |
| Kezia Ausylla Tartilla | 125450051 |
| Maria Raphita Hutauruk | 125450057 |
| Rahmad Bayu Ridho | 125450093 |
| Nadia Callysta Putri | 125450111 |
| Resti Amanda Ritonga | 125450126 |
| Yunika Br. Malau | 125450129 |

**Dosen Pengampu:**

- Mika Alvionita, S.Si., M.Si.
- Febri Dwi Irawati, M.Si.
- Dewi Indra Setiawan, S.Si., M.Si.

**Mata Kuliah:** Analisis Data Statistika (ADS) — Institut Teknologi Sumatera (ITERA)
````[cite: 1, 2, 3, 5, 15]

# Analisis Data Statistik_Kelompok 4_RB_2026
Tugas Besar ADS Kelompok 4 Kelas RB 2026

# Apakah Jam Belajar Menentukan IPK? Kajian Regresi Linier Sederhana, Korelasi Pearson, dan Uji Asumsi Klasik pada Mahasiswa

Tugas Besar Analisis Data Statistika (ADS): eksplorasi statistika deskriptif, analisis **Korelasi Pearson**, pemodelan **Regresi Linier Sederhana (OLS)**, uji signifikansi parameter (uji $t$ dan uji $F$), serta uji diagnostik asumsi klasik residual menggunakan bahasa R pada studi kasus hubungan jam belajar mingguan dan IPK mahasiswa ($n = 357$ mahasiswa)[cite: 21, 23, 31].

---

## Latar Belakang & Tujuan Penelitian

### Latar Belakang
Durasi belajar mingguan yang panjang sering diasumsikan selalu berbanding lurus dengan pencapaian Indeks Prestasi Kumulatif (IPK) yang tinggi[cite: 21, 23]. Namun, capaian akademik mahasiswa juga dipengaruhi oleh efektivitas metode belajar, manajemen waktu, pemahaman materi, serta faktor non-durasi lainnya[cite: 21, 23]. Oleh karena itu, diperlukan pengujian empiris berbasis data untuk membuktikan seberapa besar dan signifikan pengaruh jam belajar terhadap IPK[cite: 21, 23].

### Tujuan Penelitian
1. Mendeskripsikan karakteristik distribusi jam belajar mingguan dan IPK mahasiswa melalui statistika deskriptif[cite: 21, 23].
2. Mengukur arah dan kekuatan hubungan linier antara jam belajar per minggu dan IPK menggunakan korelasi Pearson[cite: 21, 23].
3. Mengestimasi persamaan model regresi linier sederhana menggunakan metode *Ordinary Least Squares* (OLS)[cite: 21, 23].
4. Menguji signifikansi parameter model secara parsial (uji $t$) dan simultan (uji $F$)[cite: 21, 23].
5. Mengevaluasi kelayakan model melalui pengujian asumsi klasik OLS (ekspektasi error, homoskedastisitas Breusch-Pagan, dan normalitas residual Shapiro-Wilk)[cite: 21, 23].

---

## Dataset & Variabel

Dataset yang digunakan adalah `Dataset_Cleaned_IPK_JamBelajar.csv` yang memuat catatan untuk **357 mahasiswa** ($n = 357$ bersih)[cite: 21, 23, 31].

| Nama File | Keterangan |
| :--- | :--- |
| `Dataset_Cleaned_IPK_JamBelajar.csv` | Dataset utama berisi data jam belajar mingguan dan IPK ($n = 357$ bersih) |
| `codeR_4_RB.Rmd` | Skrip analisis statistik, pembuatan tabel, dan visualisasi di R Markdown |
| `Poster_ADS_4_RB_2026.png` | Poster visualisasi dan ringkasan hasil analisis Tugas Besar ADS[cite: 21, 23, 31] |

**Variabel Utama yang Dianalisis:**

| Variabel | Keterangan | Peran dalam Analisis |
| :--- | :--- | :--- |
| `Jam_Belajar` ($X$) | Rata-rata jam belajar per minggu (hasil standarisasi satuan menit, rentang nilai, dan harian ke jam/minggu) | Prediktor (variabel bebas) |
| `IPK` ($Y$) | Indeks Prestasi Kumulatif mahasiswa pada rentang valid $0 < \text{IPK} \le 4{,}00$ | Respons (variabel terikat)[cite: 21, 23, 31] |

---

## Metodologi Penelitian

1. **Pembersihan & Standarisasi Data:** Menyaring nilai IPK pada rentang $0 < \text{IPK} \le 4{,}00$, menyeragamkan tanda desimal dan rentang strip, mengonversi satuan menit ke jam (`/ 60`) serta satuan harian ke mingguan (`* 7`), lalu menghapus baris `NA` hingga diperoleh $n = 357$ observasi bersih[cite: 21, 23, 31].
2. **Statistika Deskriptif:** Menghitung ukuran pemusatan dan penyebaran data (`Min`, `Q1`, `Median`, `Mean`, `Q3`, `Max`, `Varians`, dan `SD`):
   - Rata-rata sampel: $\bar{X} = \frac{\sum X_i}{n}$
   - Varians sampel: $s^2 = \frac{\sum (X_i - \bar{X})^2}{n - 1}$
   - Standar deviasi sampel: $s = \sqrt{s^2}$[cite: 21, 23, 31]
3. **Korelasi Pearson:** Mengukur arah dan keeratan hubungan linier antara jam belajar mingguan dan IPK:
   - Koefisien korelasi Pearson: $r = \frac{\sum (X_i - \bar{X})(Y_i - \bar{Y})}{\sqrt{\sum (X_i - \bar{X})^2 \sum (Y_i - \bar{Y})^2}}$
   - Statistik uji $t$ korelasi ($df = n - 2$): $t_{\text{hitung}} = \frac{r \sqrt{n - 2}}{\sqrt{1 - r^2}}$[cite: 21, 23, 31]
4. **Pemodelan Regresi Linier Sederhana (OLS):** Mengestimasi persamaan model regresi linier sederhana:
   - Persamaan model: $Y_i = \beta_0 + \beta_1 X_i + e_i$ dan $\hat{Y}_i = b_0 + b_1 X_i$
   - Estimator *slope* & intersep: $b_1 = \frac{\sum (X_i - \bar{X})(Y_i - \bar{Y})}{\sum (X_i - \bar{X})^2}$ dan $b_0 = \bar{Y} - b_1 \bar{X}$[cite: 21, 23, 31]
5. **Uji Signifikansi Parameter ($\alpha = 0{,}05$):** Melakukan uji parsial (uji $t$ untuk intersep dan *slope*) serta uji simultan (uji $F$ untuk kelayakan model secara keseluruhan)[cite: 21, 23, 31].
6. **Uji Asumsi Klasik OLS:** Mengevaluasi ekspektasi nilai error $E(e) = 0$, uji homoskedastisitas Breusch-Pagan (`bptest`), dan uji normalitas residual Shapiro-Wilk (`shapiro.test`), dilengkapi plot diagnostik `ggplot2` (*scatter plot* regresi, *Residuals vs Fitted*, *Normal Q-Q Plot*, dan histogram densitas residual)[cite: 21, 23, 31].

---

## Hasil Utama

### 1. Statistika Deskriptif ($n = 357$)

| Variabel | $n$ | Min | Q1 | Median | Mean | Q3 | Max | Varians | SD |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Jam Belajar (jam/minggu) | 357 | 0,0000 | 3,5000 | 7,0000 | 13,5581 | 17,0000 | 96,0000 | 258,3444 | 16,0731 |
| IPK | 357 | 1,4000 | 3,1600 | 3,4000 | 3,3920 | 3,6700 | 4,0000 | 0,1416 | 0,3763 |
| Varians IPK | 357 | 0,1416 | — | — | — | — | — | — | —[cite: 21, 23, 31] |

- **Jam Belajar per Minggu:** Memiliki keragaman sangat tinggi (`Varians` $= 258{,}3444$; `SD` $= 16{,}0731$) dan menceng ke kanan (*right-skewed*), ditunjukkan oleh `Mean` ($13{,}5581$) yang jauh di atas `Median` ($7{,}0000$) serta nilai maksimum $96{,}0000$ jam/minggu[cite: 21, 23, 31].
- **IPK:** Cenderung terpusat pada kategori prestasi baik hingga sangat baik dengan sebaran sempit (`Varians` $= 0{,}1416$; `SD` $= 0{,}3763$), `Mean` ($3{,}3920$) dan `Median` ($3{,}4000$) yang berdekatan, serta rentang interkuartil (`Q1`–`Q3`) $3{,}1600$ hingga $3{,}6700$[cite: 21, 23, 31].

### 2. Korelasi Pearson

- **Koefisien Korelasi ($r$):** $0{,}007941$ ($\approx 0{,}0079$), 95% CI $[-0{,}0959;\ 0{,}1116]$[cite: 21, 23, 31].
- **Statistik Uji $t$ Korelasi:** $t = 0{,}1496$ ($df = 355$, $p\text{-value} = 0{,}8811$)[cite: 21, 23, 31].
- **Keputusan ($\alpha = 0{,}05$):** Gagal tolak $H_0$ ($p = 0{,}8811 > 0{,}05$) — terdapat hubungan linier positif yang sangat lemah (mendekati nol) dan tidak signifikan secara statistik[cite: 21, 23, 31].

### 3. Estimasi Regresi Linier Sederhana (OLS) & Uji Signifikansi ($\alpha = 0{,}05$)

Persamaan model regresi terestimasi:
$$\widehat{\text{IPK}} = 3{,}389496 + 0{,}000186 \times \text{Jam\_Belajar}$$
[cite: 21, 23, 31]

| Parameter | Koefisien | Std. Error | $t_{\text{hitung}}$ | $p\text{-value}$ | Keputusan ($\alpha = 0{,}05$) |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Intersep ($\beta_0$) | 3,389496 | 0,026110 | 129,81828 | $< 2 \times 10^{-16}$ | Signifikan (Tolak $H_0$) |
| Jam Belajar per Minggu ($\beta_1$) | 0,000186 | 0,001243 | 0,14962 | 0,88115 | Tidak Signifikan (Gagal Tolak $H_0$)[cite: 21, 23, 31] |

- **Uji Simultan (Uji $F$):** $F = 0{,}02239$ ($df_1 = 1$, $df_2 = 355$, $p\text{-value} = 0{,}8811 > 0{,}05$) — model secara simultan tidak signifikan memprediksi `IPK`[cite: 21, 23, 31].
- **Kebaikan Model:** $R^2 = 0{,}000063$ ($0{,}0063\%$), $\text{Adjusted } R^2 = -0{,}002754$, dan $\text{RSE} = 0{,}3769$ ($df = 355$)[cite: 21, 23, 31].

### 4. Uji Asumsi Klasik OLS ($\alpha = 0{,}05$)

- **Ekspektasi Nilai Error $E(e) = 0$:** `Mean Residual` $= -2{,}66 \times 10^{-15}$ — asumsi terpenuhi (tidak ada bias rata-rata sistematis)[cite: 21, 23, 31].
- **Homoskedastisitas (Breusch-Pagan):** $BP = 2{,}4318$ ($df = 1$, $p\text{-value} = 0{,}1189 > 0{,}05$) — gagal tolak $H_0$, varians error konstan (homoskedastik)[cite: 21, 23, 31].
- **Normalitas Residual (Shapiro-Wilk):** $W = 0{,}9672$ ($p\text{-value} = 3{,}35 \times 10^{-7} < 0{,}05$) — tolak $H_0$, terdapat penyimpangan ekor kiri (*left-tail deviation*), namun karena ukuran sampel besar ($n = 357 > 30$), *Central Limit Theorem* menjaga keandalan inferensi[cite: 21, 23, 31].

---

## Kesimpulan & Rekomendasi

- **Pengaruh & Korelasi:** Tidak terdapat hubungan linier maupun pengaruh signifikan secara statistik antara durasi jam belajar mingguan dan IPK mahasiswa ($r = 0{,}0079$; $b_1 = 0{,}000186$; uji $t$ dan uji $F$ dengan $p = 0{,}8811 > 0{,}05$; $R^2 = 0{,}0063\%$)[cite: 21, 23, 31].
- **Kelayakan Asumsi Klasik:** Asumsi ekspektasi error nol dan homoskedastisitas Breusch-Pagan ($p = 0{,}1189$) terpenuhi, sedangkan ketidaknormalan residual Shapiro-Wilk ($p = 3{,}35 \times 10^{-7}$) teratasi oleh ukuran sampel besar ($n = 357$) melalui *Central Limit Theorem*[cite: 21, 23, 31].
- **Implikasi & Rekomendasi:** Kuantitas jam belajar mingguan saja tidak cukup menentukan capaian IPK; efektivitas metode belajar, manajemen waktu, pemahaman konsep, dan kualitas proses belajar berperan jauh lebih penting[cite: 21, 23, 31].

---

## 📁 Struktur Repositori

```text
.
├── README.md
├── codeR_4_RB.Rmd
├── Dataset_Cleaned_IPK_JamBelajar.csv
└── Poster_ADS_4_RB_2026.png
```[cite: 21, 23, 31]

---

## 🚀 Cara Menjalankan

### Prasyarat

- [R](https://cran.r-project.org/) ($\ge 4.0$)
- [RStudio](https://posit.co/download/rstudio-desktop/) (disarankan)
- Instal paket R yang diperlukan:

```r
install.packages(c("ggplot2", "lmtest", "stringr", "gridExtra", "rmarkdown"))
```[cite: 21, 23, 31]

### Langkah Menjalankan

1. Clone repositori ini:
```bash
git clone [https://github.com/](https://github.com/)<username>/Analisis-Data-Statistik_Kelompok-4_RB_2026.git
cd Analisis-Data-Statistik_Kelompok-4_RB_2026
```

2. Buka file `codeR_4_RB.Rmd` di RStudio.
3. Pastikan file `Dataset_Cleaned_IPK_JamBelajar.csv` berada di folder kerja yang sama (atau sesuaikan *path* pada fungsi `read.csv(...)`).
4. Klik tombol **Knit** di RStudio atau jalankan:
```r
rmarkdown::render("codeR_4_RB.Rmd")
```[cite: 21, 23, 31]

---

## Teknologi

- **R & R Markdown**
- **ggplot2** — visualisasi regresi dan diagnostik residual
- **lmtest** — uji Breusch-Pagan (`bptest`)
- **stringr** — pembersihan dan ekstraksi teks/angka
- **gridExtra** & **grid** — penyusunan tabel grafis[cite: 21, 23, 31]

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

**Mata Kuliah:** Analisis Data Statistika (ADS) — Institut Teknologi Sumatera (ITERA)[cite: 21, 23, 31]

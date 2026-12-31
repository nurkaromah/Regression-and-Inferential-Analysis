# Analisis Regresi dan Inferensial: Faktor-Faktor yang Berhubungan dengan Kecelakaan Lalu Lintas

## Deskripsi Project

Project ini merupakan analisis data menggunakan pendekatan **Regression and Inferential Analysis** untuk melihat hubungan antara beberapa faktor dengan jumlah kecelakaan lalu lintas.

Analisis dilakukan menggunakan metode Regresi Linear Berganda (*Multiple Linear Regression*) dengan melibatkan empat variabel independen, yaitu faktor pengemudi, faktor jalan, faktor kendaraan, dan pertumbuhan jumlah kendaraan bermotor.

Tujuan dari project ini adalah memahami hubungan antarvariabel, membangun model regresi, mengevaluasi performa model, serta melakukan pengujian statistik untuk memeriksa asumsi-asumsi regresi.

## Tujuan Analisis

1. Memahami karakteristik dan distribusi data kecelakaan lalu lintas.
2. Mengidentifikasi hubungan antara faktor-faktor yang dianalisis dengan jumlah kecelakaan lalu lintas.
3. Membangun model Regresi Linear Berganda.
4. Mengevaluasi performa model menggunakan R-squared, MSE, dan RMSE.
5. Melakukan pengujian statistik terhadap residual untuk memeriksa asumsi regresi.
6. Menginterpretasikan hasil analisis menjadi informasi yang lebih mudah dipahami.

## Dataset

Dataset yang digunakan terdiri dari **12 observasi** dengan lima variabel utama.

| Variabel | Keterangan |
|---|---|
| Jumlah Kecelakaan Lalu Lintas | Variabel dependen (Y) |
| Faktor Pengemudi | Variabel independen (X1) |
| Faktor Jalan | Variabel independen (X2) |
| Faktor Kendaraan | Variabel independen (X3) |
| Pertumbuhan Jumlah Kendaraan Bermotor | Variabel independen (X4) |

**Variabel Target (Y):**
Jumlah Kecelakaan Lalu Lintas (kasus).

**Variabel Independen (X):**
- Faktor Pengemudi (orang).
- Faktor Jalan (kasus).
- Faktor Kendaraan (kasus).
- Pertumbuhan jumlah kendaraan bermotor (unit).

## Tools dan Library

Analisis dilakukan menggunakan Python dengan beberapa library berikut:

- **Pandas** – Mengolah dan mengeksplorasi data.
- **NumPy** – Melakukan perhitungan numerik.
- **Matplotlib** – Membuat visualisasi data.
- **Seaborn** – Membuat visualisasi distribusi dan pola data.
- **Scikit-learn** – Membangun model regresi dan mengevaluasi performanya.
- **Statsmodels** – Melakukan pengujian statistik dan asumsi regresi.

## Tahapan Analisis

### 1. Data Understanding dan Descriptive Statistics

Melakukan pemeriksaan awal terhadap dataset dan menggunakan fungsi `describe()` untuk mendapatkan informasi statistik deskriptif, seperti:
- Jumlah observasi.
- Rata-rata (mean).
- Standar deviasi.
- Nilai minimum dan maksimum.
- Kuartil data.

### 2. Exploratory Data Analysis (EDA)

Melakukan eksplorasi data melalui:
- Histogram dan KDE untuk melihat distribusi masing-masing variabel.
- Scatter plot untuk melihat hubungan antara variabel independen dengan jumlah kecelakaan lalu lintas.
- Pengurutan data berdasarkan pertumbuhan jumlah kendaraan bermotor.

### 3. Regression Analysis

Membangun model Regresi Linear Berganda menggunakan `LinearRegression()` dari Scikit-learn.

Model menggunakan empat variabel independen untuk menganalisis hubungannya dengan jumlah kecelakaan lalu lintas.

### 4. Model Evaluation

Mengevaluasi performa model menggunakan tiga metrik:

- **R-squared (R²):** Mengukur proporsi variasi variabel target yang dapat dijelaskan oleh model.
- **Mean Squared Error (MSE):** Mengukur rata-rata kuadrat kesalahan prediksi.
- **Root Mean Squared Error (RMSE):** Mengukur besarnya kesalahan prediksi dalam satuan variabel target.

### 5. Inferential Analysis dan Regression Assumption Testing

Melakukan pemeriksaan asumsi regresi melalui beberapa pengujian statistik:

| Pengujian | Metode | Tujuan |
|---|---|---|
| Normalitas residual | Jarque-Bera Test | Memeriksa distribusi residual |
| Heteroskedastisitas | Goldfeld-Quandt Test | Memeriksa kesamaan varians residual |
| Autokorelasi | Durbin-Watson Test | Memeriksa indikasi autokorelasi residual |
| Autokorelasi tambahan | Ljung-Box Test | Menguji autokorelasi residual pada lag tertentu |
| Multikolinearitas | Correlation Matrix | Melihat korelasi antarvariabel independen |

## Hasil Analisis

### 1. Hasil Model Regresi

Model menghasilkan nilai sebagai berikut:

| Metrik | Hasil |
|---|---:|
| R-squared | 0.6211 |
| MSE | 46.6383 |
| RMSE | 6.8292 |

Nilai R-squared sebesar 0.6211 menunjukkan bahwa sekitar **62,11% variasi jumlah kecelakaan lalu lintas dapat dijelaskan oleh empat variabel independen dalam model**. Sementara itu, sekitar 37,89% sisanya belum dijelaskan oleh model.

### 2. Koefisien Regresi

| Variabel | Koefisien |
|---|---:|
| Faktor Pengemudi | 0.9084 |
| Faktor Jalan | 1.3439 |
| Faktor Kendaraan | 0.5014 |
| Pertumbuhan Kendaraan Bermotor | -0.0246 |

Koefisien menunjukkan arah hubungan masing-masing variabel independen dengan jumlah kecelakaan lalu lintas, dengan asumsi variabel lainnya konstan.

### 3. Hasil Pengujian Asumsi Regresi

| Pengujian | Hasil | Interpretasi |
|---|---:|---|
| Jarque-Bera (p-value) | 0.1513 | Tidak terdapat bukti yang cukup untuk menolak normalitas residual |
| Goldfeld-Quandt (p-value) | 0.1310 | Tidak terdapat bukti yang cukup untuk menolak homoskedastisitas |
| Durbin-Watson | 1.7220 | Berada dalam kisaran 1,5–2,5 |
| Ljung-Box (lag 1) | 0.7581 | Tidak terdapat bukti autokorelasi pada lag 1 |
| Ljung-Box (lag 2) | 0.8737 | Tidak terdapat bukti autokorelasi pada lag 2 |

Hasil matriks korelasi juga menunjukkan bahwa korelasi antarvariabel independen berada di bawah 0,8.

## Kesimpulan

Berdasarkan analisis yang dilakukan, model Regresi Linear Berganda memperoleh nilai R-squared sebesar 62,11%. Hal ini menunjukkan bahwa variabel faktor pengemudi, faktor jalan, faktor kendaraan, dan pertumbuhan jumlah kendaraan bermotor secara bersama-sama mampu menjelaskan sebagian variasi jumlah kecelakaan lalu lintas pada dataset.

Hasil pengujian residual juga tidak menunjukkan bukti yang cukup untuk menolak normalitas dan homoskedastisitas pada tingkat signifikansi 5%. Pengujian autokorelasi melalui Durbin-Watson dan Ljung-Box juga tidak menunjukkan indikasi autokorelasi yang signifikan.

Namun, hasil analisis ini perlu diinterpretasikan secara hati-hati karena dataset hanya terdiri dari 12 observasi. Selain itu, evaluasi model dilakukan menggunakan data yang sama dengan data pelatihan sehingga belum menggambarkan kemampuan prediksi model pada data baru.

## Pembelajaran yang Didapat

Melalui project ini, saya mempelajari dan mempraktikkan beberapa hal:

- Melakukan eksplorasi dan analisis statistik deskriptif.
- Mengidentifikasi pola hubungan antarvariabel melalui visualisasi.
- Membangun model Regresi Linear Berganda menggunakan Python.
- Mengevaluasi performa model regresi.
- Melakukan pengujian asumsi regresi menggunakan metode statistik.
- Menginterpretasikan hasil analisis untuk menghasilkan insight berbasis data.

## Struktur Repository

```text
Regression-and-Inferential-Analysis/
│
├── analisis_regresi_kecelakaan.ipynb
├── data kecelakaan.xlsx
└── README.md
```

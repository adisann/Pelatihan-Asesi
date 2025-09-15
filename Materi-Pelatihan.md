# Panduan Data Analyst: Studi Kasus Analisis Pasar Mobil Eropa

Panduan ini menjelaskan langkah-langkah analisis data menggunakan studi kasus **Analisis Data Penjualan Mobil di Uni Eropa dari tahun 2015 hingga 2023**.

## 1. Identifikasi Kebutuhan Data

Setiap proyek analisis data dimulai dari pertanyaan sederhana: "Data apa yang dibutuhkan dan untuk apa?". Ini adalah langkah paling penting sebelum memulai analisis.

### a. Menentukan Data yang Akan Digunakan

Dalam proyek ini, data utama adalah **`EUROPEAN VEHICLE MARKET STATISTICS 2024-25.pdf`**. File ini berisi informasi penjualan mobil di berbagai negara Eropa.

**Hal-hal yang perlu diperhatikan**:
- **Sumber Data**: File PDF yang diberikan oleh pembimbing atau klien
- **Format Data**: PDF yang perlu diubah ke format yang lebih mudah diolah (seperti Excel)
- **Kualitas Data**: Perlu dicek apakah datanya lengkap dan benar

### b. Menentukan Jenis Analisis yang Akan Dilakukan

Ada beberapa jenis analisis yang bisa dilakukan:

- **Analisis Deskriptif**: Menjawab "apa yang terjadi?"
  - Contoh: Berapa total penjualan mobil di Jerman tahun 2023?
  - Contoh: Merek mobil apa yang paling laris?

- **Analisis Diagnostik**: Menjawab "mengapa hal itu terjadi?"
  - Contoh: Mengapa penjualan mobil listrik naik drastis di Swedia?

- **Analisis Prediktif**: Menjawab "apa yang akan terjadi?"
  - Contoh: Berapa prediksi penjualan mobil tiap negara di tahun 2024?

---

## 2. Mengambil Data

Setelah tahu data apa yang dibutuhkan, langkah selanjutnya adalah mengambil datanya. Cara mengambil data bisa berbeda-beda tergantung sumbernya.

### a. Memilih Tools untuk Mengambil Data

Tujuan: Mengubah data dari file PDF yang susah diolah menjadi file Excel atau CSV yang mudah dianalisis.

**Tools yang bisa digunakan**:
- **Python**: Menggunakan library khusus untuk membaca PDF
- **Copy-paste manual**: Untuk data yang tidak terlalu banyak
- **Website converter**: Menggunakan website online untuk mengubah PDF ke Excel

**Tools lain untuk sumber data berbeda**:
- **SQL**: Untuk mengambil data dari database
- **API**: Untuk mengambil data dari aplikasi web
- **Web scraping**: Untuk mengambil data langsung dari website

### Praktik Mengambil Data

**Menggunakan Website Converter**

Salah satu website yang mudah digunakan adalah [ilovepdf.com](https://www.ilovepdf.com/pdf_to_excel).

![Tampilan halaman ilovepdf.com](Gambar/Tampilan%20Ilovepdf.png)

Langkah-langkahnya sangat mudah:
1. Pilih file PDF yang mau diubah
2. Klik tombol convert
3. Download hasilnya

Hasilnya adalah file Excel yang siap untuk dibersihkan dan dirapikan.

---

## 3. Menggabungkan Data

Data biasanya tersebar di beberapa tempat atau format yang berbeda. Tugas ini adalah menyatukan semua data menjadi satu.

### a. Memeriksa Kualitas Data Setelah Digabung

Data dalam PDF biasanya terpisah per tahun di halaman yang berbeda. Proses ini menggabungkan semua data menjadi satu tabel besar.

**Yang perlu diperiksa**:
1. **Nama kolom**: Pastikan nama kolom sama untuk semua tahun
2. **Format data**: Pastikan angka tetap berbentuk angka, teks tetap berbentuk teks
3. **Data duplikat**: Pastikan tidak ada data yang muncul dua kali

Hasil akhirnya adalah satu file master (contoh: `european_car_sales_2015_2023.csv`) yang berisi semua data dari 2015-2023.

### Praktik Menggabungkan Data

**Membersihkan Data Secara Manual**

![Tampilan Data Awal](Gambar/Tampilan%20Data%20Awal.png)

Data hasil convert dari PDF biasanya masih berantakan. Perlu dibersihkan dulu:

1. **Pisahkan data**: Bagi data berdasarkan tahun dan kategori (brand atau negara)
   ![Contoh Hasil Pemisahan Data di Excel](Gambar/Contoh%20Hasil%20Pemisahan%20Data%20di%20Excel.png)

2. **Rapikan format**: Gunakan Excel atau Python untuk merapikan format

3. **Gabungkan data**: Satukan semua data per kategori
   ![Contoh Penggabungan Kategori Brand](Gambar/Contoh%20Penggabungan%20Kategori%20Brand.png)

4. **Simpan hasil**: Export ke format Excel untuk analisis selanjutnya

---

## 4. Menjelajahi Data (Exploratory Data Analysis)

Tahap ini adalah proses "berkenalan" dengan data. Tujuannya untuk mengetahui pola, keanehan, dan informasi awal dari data.

### a. Menganalisis Jenis Data dan Hubungannya

**Jenis-jenis data**:
- **Data Kategori**: Data yang berupa kelompok atau kategori (contoh: `Country`, `Brand`)
- **Data Angka**: Data berupa angka (contoh: `Total Sales`, `Engine Power`, `CO2 Emission`)

**Mencari hubungan antar data**:
- Apakah ada hubungan antara kekuatan mesin dengan emisi CO2?
- Apakah negara kaya lebih banyak beli mobil listrik?

### b. Memahami Karakteristik Data dengan Grafik

**Statistik sederhana**:
- **Rata-rata**: Nilai tengah dari semua data
- **Median**: Nilai di posisi tengah ketika data diurutkan
- **Range**: Selisih nilai tertinggi dan terendah

**Jenis-jenis grafik**:
- **Histogram**: Untuk melihat sebaran data angka
- **Bar Chart**: Untuk membandingkan kategori
- **Line Chart**: Untuk melihat tren dari waktu ke waktu

### Praktik Menjelajahi Data

Menggunakan data `df_country` dan `df_brand` yang sudah digabung.

**a. Menganalisis Jenis Data**

```python
print("=== Info df_country ===")
print(df_country.info(), "\n")

print("=== Info df_brand ===")
print(df_brand.info(), "\n")
```

![Potongan Tipe Data df_country](Gambar/Potongan%20Tipe%20Data%20df_country.png)

Dari output bisa dilihat tipe data setiap kolom. "Object" artinya kategori, "float/int" artinya angka.

**Melihat hubungan antar data**:

```python
import matplotlib.pyplot as plt
import seaborn as sns

plt.figure(figsize=(6,4))
sns.scatterplot(data=df_brand, x="Engine Power [kW]", y="CO2 [g/km]")
plt.title("Hubungan Engine Power vs CO2 Emission")
plt.show()
```

![Scatter Plot Engine Power vs CO2](<Gambar/Relasi Engine VS CO2.png>)

Hasilnya menunjukkan tidak ada hubungan yang jelas antara kekuatan mesin dengan emisi CO2.

**b. Statistik Dasar Data**

```python
print("\n=== Statistik df_country ===")
print(df_country.describe(include="all"))

print("\n=== Statistik df_brand ===")
print(df_brand.describe(include="all"))
```

![Contoh Output Statistika Deskriptif](Gambar/Contoh%20Output%20Statistika%20Deskriptif.png)

**Membuat grafik**:

```python
# Histogram untuk melihat sebaran Engine Power
plt.figure(figsize=(6,4))
sns.histplot(df_brand["Engine Power [kW]"], bins=10, kde=True)
plt.title("Sebaran Engine Power")
plt.show()
```

![Histogram Engine Power](Gambar/Histogram%20Engine%20Power.png)

```python
# Bar chart untuk membandingkan total sales per brand
plt.figure(figsize=(12,8))
sns.barplot(data=df_brand, x="Total Sales", y="Brand", estimator=sum)
plt.title("Total Penjualan per Brand")
plt.show()
```

![Barchart Sales per Brand](Gambar/Barchart%20Sales%20per%20Brand.png)

```python
# Line chart untuk melihat tren penjualan per tahun
plt.figure(figsize=(6,4))
sns.lineplot(data=df_country, x="Year", y="Total Sales", marker="o")
plt.title("Tren Penjualan per Tahun")
plt.show()
```

![Tren Penjualan per Tahun](Gambar/Tren%20Penjualan%20per%20Tahun.png)

---

## 5. Memeriksa dan Membersihkan Data

Tidak ada data yang sempurna. Tahap ini memastikan data sebersih dan selengkap mungkin.

### a. Mencari Data yang Hilang

Perlu dicari **missing values** (data kosong atau hilang).

Contoh dari data 2023:
> Tesla `308,404` `3` `0` `0` `0` `100` `0` `253` **–** `1992` `0`

Perhatikan, kolom `Engine size [ccm]` untuk Tesla kosong (tanda "–"). Ini wajar karena mobil listrik tidak punya mesin bensin. Tapi kalau `Total Sales` yang kosong, itu masalah besar.

### b. Cara Mengatasi Data yang Hilang

Ada beberapa cara mengatasi data yang hilang:

1. **Hapus baris**: Kalau data yang hilang sedikit, hapus saja baris tersebut
2. **Isi dengan rata-rata**: Ganti data yang hilang dengan nilai rata-rata
3. **Biarkan kosong**: Kalau memang wajar kosong (seperti Engine size Tesla)
4. **Cari data asli**: Cara terbaik adalah mencari data yang benar

### Praktik Memeriksa Data

**a. Mencari data yang hilang**

```python
print("=== Data Hilang df_country ===")
print(df_country.isnull().sum())
print("\n=== Data Hilang df_brand ===")
print(df_brand.isnull().sum())
```

![Contoh Nilai Hilang df_country](Gambar/Contoh%20Nilai%20Hilang%20df_country.png)

**b. Cara mengatasinya**

```python
# 1. Hapus baris yang ada data hilang
df_country_drop = df_country.dropna()
df_brand_drop = df_brand.dropna()

# 2. Isi dengan nilai tengah (median)
df_country_fill = df_country.fillna(df_country.median(numeric_only=True))
df_brand_fill = df_brand.fillna(df_brand.median(numeric_only=True))

# 3. Perlakuan khusus (Engine size Tesla = 0)
df_brand_special = df_brand.copy()
df_brand_special.loc[df_brand_special["Brand"] == "Tesla", "Engine size [cc]"] = 0
```

---

## 6. Menentukan Focus Analisis

Setelah data bersih, perlu menentukan dengan jelas apa yang mau dianalisis.

### a. Menentukan Kriteria dan Cara Memilih Data

Berdasarkan instruksi, focus pada data tertentu:
- **Kriteria**: Data tahun 2023
- **Cara**: Filter data untuk hanya mengambil data 2023 saja

### b. Memahami Struktur Data

Konsep dasar struktur data:

**Kolom (Attributes)** - Karakteristik atau sifat dari setiap data:
- `Country` atau `Brand`
- `Total new sales/registrations`
- `Diesel [%]`
- `Engine Power [kW]`
- `CO2 [g/km]`
- Dan kolom lainnya

**Baris (Records)** - Satu entitas atau objek dalam data:
- Dalam tabel negara: satu baris = data untuk satu negara
- Dalam tabel brand: satu baris = data untuk satu merek mobil

**Contoh**:
`Germany 2,764,496 26 22 3.4 6.3 18.9 0.5 134 1724 1632 113`

- **Baris ini**: Data untuk negara Germany
- **Kolomnya**: Total sales = 2,764,496, Diesel = 22%, Engine Power = 134 kW, dll.

---

## 7. Membuat Business Intelligence

Ini adalah bagian inti: mengubah data menjadi informasi yang berguna untuk pengambilan keputusan.

### a. Membuat Dashboard

**Dashboard** adalah kumpulan grafik yang menampilkan informasi penting secara ringkas. Dashboard untuk proyek ini bisa berisi:
- Pie chart untuk pangsa pasar merek mobil
- Line chart untuk tren penjualan 2015-2023
- Filter untuk memilih tahun atau negara tertentu

### Praktik Membuat Dashboard

**Menggunakan Tableau**:

1. **Buka aplikasi Tableau**
   ![Halaman Awal Tableau](Gambar/Halaman%20Awal%20Tableau.png)

2. **Import file Excel yang sudah disiapkan**
   ![Halaman Data Tableau](Gambar/Halaman%20Data%20Tableau.png)

3. **Masuk ke worksheet**
   ![Halaman Awal Sheet 1](Gambar/Halaman%20Awal%20Sheet%201.png)

4. **Buat Pie Chart**
   ![Membuat Pie Chart Tableau](Gambar/Membuat%20Pie%20Chart%20Tableau.png)
   ![Membuat Sets](Gambar/Membuat%20Sets.png)
   ![Membuat Calculated Field](Gambar/Membuat%20Calculated%20Field.png)
   
   **Hasil Pie Chart**:
   ![Contoh Hasil Pie Chart](Gambar/Contoh%20Hasil%20Pie%20Chart.png)

5. **Buat Line Chart**
   ![Membuat Line Chart Tren Penjualan](Gambar/Membuat%20Line%20Chart%20Tren%20Penjualan.png)

6. **Gabungkan jadi Dashboard**
   ![Contoh Dashboard](Gambar/Contoh%20Dashboard.png)

### b. Analisis Hubungan Data (Fokus Tahun 2023)

**1. Berat Mobil per Negara**
- **Tujuan**: Melihat apakah ada perbedaan berat mobil antar negara
- **Grafik**: Bar chart untuk rata-rata berat mobil per negara

![Contoh Visualisasi Vehicle Mass in Running Order](Gambar/Contoh%20Visualisasi%20Vehicle%20Mass%20in%20Running%20Order.png)

**2. Kekuatan Mesin per Merek**
- **Tujuan**: Mengetahui merek mana yang paling kuat mesinnya
- **Grafik**: Bar chart diurutkan dari yang tertinggi ke terendah

![Contoh Hasil Visualisasi Engine Power by Brand](Gambar/Contoh%20Hasil%20Visualisasi%20Engine%20Power%20by%20Brand.png)

### c. Analisis Tren Mobil Ramah Lingkungan (2015-2023)

**Definisi**: Mobil ramah lingkungan = mobil hybrid + plug-in hybrid + mobil listrik

**Analisis**:
- **Per Negara**: Line chart yang menunjukkan pertumbuhan mobil ramah lingkungan di beberapa negara
- **Per Merek**: Stacked bar chart untuk melihat kontribusi setiap merek

![Visualisasi Tren Penjualan Mobil Ramah Lingkungan di 3 Negara Teratas](Gambar/Visualisasi%20Tren%20Penjualan%20Mobil%20Ramah%20Lingkungan%20di%203%20Negara%20Teratas.png)

![Visualisasi Berdasarkan Brand](Gambar/Visualisasi%20Berdasarkan%20Brand.png)

### d. Prediksi Penjualan 2024

**Tujuan**: Memperkirakan total penjualan setiap negara di tahun 2024

**Metode**: Menggunakan Polynomial Regression karena pola penjualan membentuk kurva

### Praktik Membuat Model Prediksi

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from sklearn.preprocessing import PolynomialFeatures
from sklearn.linear_model import LinearRegression

predictions = []

for country, group in df.groupby("Country"):
    group = group.dropna(subset=["Year", "Total Sales"]).sort_values("Year")
    if len(group) == 0: 
        continue  

    X = group["Year"].values.reshape(-1, 1)
    y = group["Total Sales"].values

    if len(group) == 1:
        pred_2024 = y[0]  
        model_type = "Data Tetap (1 data)"
    elif len(group) == 2:
        model = LinearRegression().fit(X, y)
        pred_2024 = model.predict([[2024]])[0]
        model_type = "Model Linear (2 data)"
    else:
        poly = PolynomialFeatures(degree=2)
        X_poly = poly.fit_transform(X)
        model = LinearRegression().fit(X_poly, y)
        pred_2024 = model.predict(poly.transform([[2024]]))[0]
        model_type = "Model Kurva (3+ data)"

    pred_2024 = max(0, pred_2024)

    predictions.append({
        "Country": country,
        "Prediksi 2024": pred_2024,
        "Model": model_type,
        "Data Tersedia": len(group)
    })

    if len(group) > 1:
        plt.figure(figsize=(6,4))
        plt.scatter(X, y, label="Data Sejarah", color='blue', s=60)
        
        if len(group) == 2:
            X_plot = np.linspace(X.min(), 2025, 50).reshape(-1,1)
            y_plot = model.predict(X_plot)
            plt.plot(X_plot, y_plot, 'r--', label="Tren Linear")
        else:
            poly = PolynomialFeatures(degree=2)
            X_poly_full = poly.fit_transform(X)
            model_full = LinearRegression().fit(X_poly_full, y)
            X_plot = np.linspace(X.min(), 2025, 100).reshape(-1,1)
            y_plot = model_full.predict(poly.transform(X_plot))
            plt.plot(X_plot, y_plot, 'r--', label="Tren Kurva")
        
        plt.scatter(2024, pred_2024, color='green', marker='X', s=120, label="Prediksi 2024")
        plt.title(f"{country} — {model_type}")
        plt.xlabel("Tahun")
        plt.ylabel("Total Sales")
        plt.legend()
        plt.grid(True)
        plt.show()

hasil = pd.DataFrame(predictions).sort_values("Prediksi 2024", ascending=False)
print("HASIL PREDIKSI 2024:")
print(hasil.to_string(index=False, float_format='{:,.0f}'.format))
```

![Hasil Prediksi Polynomial](Gambar/Hasil%20Prediksi%20Polynomial.png)

---

## 8. Membuat Laporan Hasil Analisis

Langkah terakhir adalah menyampaikan hasil analisis. Analisis yang bagus tidak berguna jika tidak bisa dipahami orang lain.

### a. Struktur Laporan yang Baik

Laporan yang baik harus berisi:

1. **Ringkasan**: Poin-poin penting di awal laporan
2. **Latar Belakang**: Mengapa analisis ini dilakukan dan apa tujuannya
3. **Cara Kerja**: Penjelasan singkat tentang data yang digunakan dan langkah-langkah analisis
4. **Hasil**: Tampilkan grafik dan jelaskan temuan yang didapat
5. **Prediksi**: Hasil ramalan untuk tahun 2024 dengan penjelasan cara membuatnya
6. **Kesimpulan**: Ringkas temuan utama dan berikan saran berdasarkan data

**Tips penting**: Ceritakan seperti bercerita kepada teman. Pastikan orang yang baca mengerti tidak hanya *apa* yang ditemukan, tetapi juga *mengapa* itu penting dan *apa* yang harus dilakukan selanjutnya.
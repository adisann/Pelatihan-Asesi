#  Materi Pelatihan Data Analyst: Studi Kasus Analisis Pasar Mobil Eropa

Studi kasus yang digunakan adalah **Analisis Data Penjualan Mobil di Uni Eropa dari tahun 2015 hingga 2023**.

## 1. Identifikasi Kebutuhan Data

Setiap proyek analisis data dimulai dari pertanyaan "Data apa yang dibutuhkan dan untuk apa datanya?". Ini adalah konsep fundamental pada setiap memulai proyek analisis data.

#### a. Tentukan Aset Data Organisasi dan Aspek Pengelolaannya

Dalam konteks ini, **aset data** yang digunakan adalah `EUROPEAN VEHICLE MARKET STATISTICS 2024-25.pdf`. Aset ini berisi data historis penjualan mobil di berbagai negara Eropa.

**Aspek pengelolaannya** mencakup:
* **Sumber**: Data berasal dari dokumen PDF internal yang diberikan oleh "asesor" atau pemangku kepentingan.
* **Aksesibilitas**: Data sudah tersedia, namun dalam format yang tidak terstruktur (PDF), sehingga perlu diekstrak terlebih dahulu.
* **Kualitas**: Perlu untuk memeriksa apakah data ini akurat, lengkap, dan konsisten dari tahun ke tahun.

#### b. Lakukan Identifikasi Tipe Model Operasional Data

Model operasional data adalah "cara menggunakan data". Untuk proyek ini, akan diterapkan beberapa model:
* **Analisis Deskriptif**: Menjelaskan "apa yang terjadi" pada data historis. Contoh: *Berapa total penjualan mobil di Jerman pada tahun 2023?* atau *Merek mobil mana yang paling populer?*
* **Analisis Diagnostik**: Mencari tahu "mengapa sesuatu terjadi". Contoh: *Mengapa penjualan mobil listrik meningkat tajam di Swedia?*
* **Analisis Prediktif**: Memprediksi "apa yang akan terjadi" di masa depan. Contoh: *Berapa prediksi total penjualan mobil di setiap negara pada tahun 2024?*

---

## 2. Mengambil Data

Setelah tahu data apa yang dibutuhkan, langkah selanjutnya adalah mengambilnya. Dalam dunia nyata, proses ini bisa sangat bervariasi.

#### a. Tentukan Tools Pengambilan Data Sesuai Tujuan Teknis

Tujuan teknis kita adalah mengubah data dari PDF yang sulit diolah menjadi format tabel yang rapi (seperti file CSV atau Excel).

* **Kasus Saat Ini**: Data sudah diberikan dalam bentuk file PDF. Tools yang bisa digunakan adalah:
    * **Python**: Dengan library seperti `PyMuPDF` atau `Tabula-py` untuk mengekstrak tabel dari PDF secara otomatis.
    * **Manual Copy-Paste**: Untuk data yang tidak terlalu besar, penyalinan manual bisa menjadi opsi, meskipun rentan terhadap kesalahan.
    * **Ekstrak ke Excel**: Data dapat diekstrak bisa melalui website online, bisa mencari dengan keyword "pdf to excel" atau "ekstrak pdf ke excel", dengan tujuan untuk mempermudah penggunaan data. 

* **Skenario Lain**:
    * **Database**: Menggunakan SQL (Structured Query Language) untuk mengambil data dari database perusahaan.
    * **API (Application Programming Interface)**: Mengambil data dari layanan web seperti media sosial atau data cuaca.
    * **Web Scraping**: Mengekstrak data langsung dari halaman web menggunakan tools seperti `BeautifulSoup` atau `Scrapy` di Python.

##### Praktek Pengambilan Data 
- Mengekstrak Menggunakan Website
Salah satu website yang dapat digunakan adalah [ilovepdf.com](https://www.ilovepdf.com/pdf_to_excel).
![Tampilan halaman ilovepdf.com](<Gambar/Tampilan Ilovepdf.png>)
Langkah-langkah yang dibutuhkan sangat singkat:
1. Pilih file PDF yang akan digunakan
2. Konversikan langsung
3. Unduh file hasil konversi
Setelah semua itu akan mendapatkan file excel yang **siap** untuk **dirapikan**
---

## 3. Mengintegrasikan Data

Data sering kali datang dari berbagai sumber atau dalam format yang terpecah-pecah. Tugas kita adalah menyatukannya.

#### a. Integritas Data Diperiksa Sesuai Tujuan Teknis

Data kita terpisah per tahun di halaman yang berbeda dalam PDF. Proses integrasi melibatkan penggabungan semua data ini menjadi satu tabel utama.

**Pemeriksaan Integritas Data** adalah proses memastikan data tetap akurat dan konsisten setelah digabungkan. Hal-hal yang perlu diperiksa:
1.  **Konsistensi Kolom**: Pastikan nama kolom dan urutannya sama untuk setiap tahun. Jika ada perbedaan (misalnya, "CO2" di satu tahun dan "CO2 emissions" di tahun lain), kita harus menstandarkannya.
2.  **Format Data**: Pastikan tipe data di setiap kolom konsisten. Angka harus dalam format numerik, teks sebagai string, dan sebagainya.
3.  **Duplikasi**: Periksa apakah ada baris data yang terduplikasi setelah penggabungan.

Langkah praktisnya adalah membuat satu *master file* (misalnya, `european_car_sales_2015_2023.csv`) yang berisi semua data dari tahun 2015 hingga 2023.
##### Praktek Integrasi Data 
- Membersihkan manual
![Tampilan Data Awal](<Gambar/Tampilan Data Awal.png>)
Data yang didapatkan setelah proses konversi adalah seperti ini, dan data ini masih butuh pembersihan, pengaturan format, pengecekan data, dan lainnya. Hal yang paling awal perlu dilakukan adalah membuat data menjadi lebih terstruktur, langkah-langkahnya adalah:
1. Memisahkan Data per tahun, dan per kategori (apakah *brand* / *country*)
![Contoh Hasil Pemisahan Data di Excel](<Gambar/Contoh Hasil Pemisahan Data di Excel.png>)
2. Gunakan Python/Peralatan Lain untuk Pemformatan Data
2. Gabungkan Data per Kategori untuk Membentuk Data Master
![Contoh Penggabungan Kategori Brand](<Gambar/Contoh Penggabungan Kategori Brand.png>)
3. Ekspor Data Menjadi Excel
---

## 4. Menelaah Data (Exploratory Data Analysis - EDA)

Ini adalah fase untuk "berkenalan" dengan data. Tujuannya adalah untuk menemukan pola, anomali, dan pemahaman awal.

#### a. Lakukan Analisis Tipe dan Relasi Data

Pertama, identifikasi tipe data setiap kolom:
* **Kategorikal**: Data yang merepresentasikan kategori. Contoh: `Country`, `Brand`.
* **Numerik**: Data yang berupa angka. Contoh: `Total new sales/registrations`, `Engine Power [kW]`, `CO2 WLTP [g/km]`.

Selanjutnya, kita cari relasi antar data. Contoh hipotesis:
* *Apakah ada hubungan antara kekuatan mesin (`Engine power`) dengan emisi CO2?* (Bisa diuji dengan scatter plot).
* *Apakah negara dengan pendapatan per kapita lebih tinggi cenderung membeli mobil listrik lebih banyak?* (Membutuhkan data eksternal untuk pengayaan).

#### b. Tentukan Karakteristik Data dan Sajikan dengan Visualisasi

Kita gunakan statistik sederhana untuk memahami distribusi data:
* **Ukuran Pemusatan**: Rata-rata (*mean*), median, modus.
* **Ukuran Sebaran**: Standar deviasi, rentang nilai (minimum dan maksimum).

Visualisasi adalah cara paling efektif untuk memahami karakteristik data.
* **Histogram**: Untuk melihat distribusi data numerik (misalnya, distribusi kekuatan mesin).
* **Bar Chart**: Untuk membandingkan data antar kategori (misalnya, total penjualan per negara).
* **Line Chart**: Untuk melihat tren dari waktu ke waktu (misalnya, tren penjualan mobil listrik dari 2015-2023).

##### Praktek Menelaah Data
Contoh pada praktek ini menggunakan variabel `df_country` dan `df_brand` yang merupakan hasil dari *merging*/penggabungan data per kategori.
a. Analisis Tipe dan Relasi Data
Berikut adalah contoh analisis tipe data:

```python
print("=== Info df_country ===")
print(df_country.info(), "\n")

print("=== Info df_brand ===")
print(df_brand.info(), "\n")
```
Contoh output
![Potongan Tipe Data df_country](<Gambar/Potongan Tipe Data df_country.png>)
Sehingga dapat dilihat bahwa pada bagian kanan ada `Dtype` yang merupakan tipe data dari setiap kolom. Object menandakan data bertipe kategorikal, float/int menandakan data bertipe numerik

Selanjutnya adalah contoh pembuatan relasi antar data:


```python
import matplotlib.pyplot as plt
import seaborn as sns


plt.figure(figsize=(6,4))
sns.scatterplot(data=df_brand, x="Engine Power [kW]", y="CO2 [g/km]",)
plt.title("Relasi Engine Power vs CO2 Emission")
plt.show() 
```
![Relasi Engine VS CO2](<Gambar/Relasi Engine VS CO2.png>)
Hasilnya menunjukkan belum ada relasi yang signifikan antara engine power dengan emisi CO2

b. Karakteristik Data Statistik
Untuk menunjukkan data statistik, dapat menggunakan kode sebagai berikut:
```python
print("\n=== Statistik df_country ===")
print(df_country.describe(include="all"))

print("\n=== Statistik df_brand ===")
print(df_brand.describe(include="all"))
```
Contoh output
![Contoh Output Statistika Deskriptif](<Gambar/Contoh Output Statistika Deskriptif.png>)

Atau bisa menggunakan visualisasi seperti histogram, line chart, bar chart.
```python
# Histogram distribusi Engine Power
plt.figure(figsize=(6,4))
sns.histplot(df_brand["Engine Power [kW]"], bins=10, kde=True)
plt.title("Distribusi Engine Power")
plt.xlabel("Engine Power [kW]")
plt.ylabel("Frekuensi")
plt.show()
```
![Histogram Engine Power](<Gambar/Histogram Engine Power.png>)
```python
# Bar chart total sales per Brand
plt.figure(figsize=(12,8))
sns.barplot(data=df_brand, x="Total Sales", y="Brand", estimator=sum)
plt.title("Total Sales per Brand")
plt.show()
```
![Barchart Sales per Brand](<Gambar/Barchart Sales per Brand.png>)
```python
# Line chart tren Total Sales per tahun
plt.figure(figsize=(6,4))
sns.lineplot(data=df_country, x="Year", y="Total Sales", marker="o")
plt.title("Tren Penjualan per Tahun")
plt.show()
```
![Tren Penjualan per Tahun](<Gambar/Tren Penjualan per Tahun.png>)

---

## 5. Memvalidasi Data

Tidak ada data yang sempurna. Validasi adalah proses untuk memastikan data kita sebersih dan selengkap mungkin.

#### a. Lakukan Pengecekan Kelengkapan Data

Kita harus mencari **missing values** (data yang hilang atau kosong).
Misalnya dari data 2023:
> Tesla `308,404` `3` `0` `0` `0` `100` `0` `253` **–** `1992` `0`

Perhatikan, kolom `Engine size [ccm]` untuk **Tesla** kosong (ditandai dengan "–"). Ini masuk akal karena mobil listrik murni tidak memiliki mesin pembakaran internal, sehingga tidak ada 'ccm'. Ini adalah contoh *missing value* yang disengaja. Namun, jika data `Total new sales` yang kosong, itu adalah masalah yang harus ditangani.

#### b. Buatlah Rekomendasi Kelengkapan Data

Tergantung pada kasusnya, ada beberapa cara menangani data yang hilang:
1.  **Hapus Baris (Deletion)**: Jika jumlah data yang hilang sangat sedikit, kita bisa menghapus baris tersebut.
2.  **Isi dengan Nilai Statistik (Imputation)**: Mengisi nilai yang hilang dengan rata-rata, median, atau modus dari kolom tersebut.
3.  **Biarkan Apa Adanya**: Dalam kasus seperti `Engine size` untuk Tesla, membiarkannya kosong atau mengisinya dengan 0 adalah pilihan yang tepat karena memang tidak ada nilainya.
4.  **Cari Data Sebenarnya**: Jika memungkinkan, cara terbaik adalah mencari data yang benar dari sumber aslinya.

##### Praktek Menelaah Data
a. Pengecekan Kelengkapan Data

```python
print("=== Nilai Hilang df_country ===")
print(df_country.isnull().sum())
print("\n=== Nilai Hilang df_brand ===")
print(df_brand.isnull().sum())
```
Contoh Output
![Contoh Nilai Hilang df_country](<Gambar/Contoh Nilai Hilang df_country.png>)
b. Rekomendasi Kelengkapan Data
```python
# 1. Hapus baris dengan missing value
df_country_drop = df_country.dropna()
df_brand_drop = df_brand.dropna()

# 2. Isi dengan median
df_country_fill = df_country.fillna(df_country.median(numeric_only=True))
df_brand_fill = df_brand.fillna(df_brand.median(numeric_only=True))

# 3. Biarkan apa adanya (contoh Engine size Tesla diisi 0)
df_brand_special = df_brand.copy()
df_brand_special.loc[df_brand_special["Brand"] == "Tesla", "Engine size [cc]"] = 0
```

---

## 6. Menentukan Objek Data

Setelah data bersih dan tervalidasi, perlu mendefinisikan secara jelas apa yang menjadi objek analisis.

#### a. Tentukan Kriteria dan Teknik Pemilihan Data

Berdasarkan instruksi, fokus pada data spesifik untuk analisis tertentu.
* **Kriteria**: Data tahun 2023.
* **Teknik Pemilihan**: Melakukan *filtering* atau penyaringan pada dataset utama untuk hanya mengambil data dari tahun tersebut.

#### b. Tentukan Attributes (Columns) dan Records (Rows) Data

Ini adalah konsep fundamental dalam data terstruktur.
* **Attributes (Kolom)**: Ini adalah karakteristik atau properti dari setiap catatan. Dalam data, *attributes* adalah:
    * `Country` atau `Brand` (tergantung pada tabelnya)
    * `Total new sales/registrations`
    * `Total new sales/registrations [%]`
    * `Diesel [%]`
    * `Full hybrid (excl. plug-in hybrid) [%]`
    * `Plug-in hybrid [%]`
    * `Battery electric / fuel cell [%]`
    * `Natural gas (mono-/bivalent, incl. LPG) [%]`
    * `Engine Power [kW]`
    * `Engine size [ccm]`
    * `Mass in running order [kg]`
    * `CO2 WLTP [g/km]`
    * dst

* **Records (Baris)**: Ini adalah satu entitas atau observasi tunggal dalam dataset. Setiap baris mewakili data untuk satu kategori pada waktu tertentu.
    * Dalam tabel per negara, satu *record* adalah data agregat untuk satu negara. Contoh: **Germany**, **France**, **Italy**.
    * Dalam tabel per merek, satu *record* adalah data agregat untuk satu merek mobil. Contoh: **VW**, **Toyota**, **BMW**.

Jadi, untuk data ini:
`Germany 2,764,496 26 22 3.4 6.3 18.9 0.5 134 1724 1632 113`

* **Record**: Merepresentasikan data untuk negara **Germany**.
* **Attributes**: `Total new sales/registrations` adalah `2,764,496`, `Diesel [%]` adalah `22`, `Engine Power [kW]` adalah `134`, dan seterusnya.

---

## 7. Membuat Business Intelligence

Ini adalah inti dari pekerjaan kita: mengubah data menjadi wawasan yang bisa ditindaklanjuti.

#### a. Membuat Dashboard

**Dashboard** adalah kumpulan visualisasi data yang menyajikan informasi penting secara ringkas. Untuk proyek ini, dashboard bisa berisi:
* Grafik pangsa pasar (pie chart) untuk merek-merek mobil teratas.
* Grafik tren (line chart) penjualan dari 2015-2023.
* Filter interaktif untuk memilih tahun atau negara tertentu.

##### Praktek Pembuatan Dashboard
Buka aplikasi pembuat dashboard, seperti Tableau, PowerBI, Looker, dan lainnya. Dalam contoh ini akan menggunakan Tableau, dengan langkah-langkah:
1. Buka Aplikasi
![Halaman Awal Tableau](<Gambar/Halaman Awal Tableau.png>)
2. Pilih File Excel Gabungan yang Telah Diekspor Tadi
![Halaman Data Tableau](<Gambar/Halaman Data Tableau.png>)
3. Masuk ke Sheet 1
![Halaman Awal Sheet 1](<Gambar/Halaman Awal Sheet 1.png>)
4. Membuat PieChart, dengan cara membuat sets, dan membuat calculated field
![Membuat Pie Chart Tableau](<Gambar/Membuat Pie Chart Tableau.png>)
![Membuat Sets](<Gambar/Membuat Sets.png>)
![Membuat Calculated Field](<Gambar/Membuat Calculated Field.png>)
Berikut contoh hasil pie chart-nya
![Contoh Hasil Pie Chart](<Gambar/Contoh Hasil Pie Chart.png>)
5. Buat Line Chart
![Membuat Line Chart Tren Penjualan](<Gambar/Membuat Line Chart Tren Penjualan.png>)
6. Buat Dashboard
Dari hasil pie chart dan line chart tadi, gabungkan chart-nya dan jadikan 1 dashboard interaktif yang memiliki filter. Berikut adalah contoh dari dashboard-nya
![Contoh Dashboard](<Gambar/Contoh Dashboard.png>)

#### b. Analisis Keterkaitan (Data Tahun 2023)

1.  **Vehicle mass in running order by country**:
    * **Tujuan**: Memahami apakah ada perbedaan rata-rata berat kendaraan antar negara.
    * **Visualisasi**: **Bar chart** atau **Box plot**. Bar chart akan menunjukkan rata-rata berat per negara, sedangkan box plot akan menunjukkan distribusi berat (termasuk median, kuartil, dan outlier).

Contoh hasil visualisasi: ![Contoh Visualisasi Vehicle Mass in Running Order](<Gambar/Contoh Visualisasi Vehicle Mass in Running Order.png>)

2.  **Engine power by brand**:
    * **Tujuan**: Mengetahui merek mana yang cenderung memproduksi mobil dengan mesin paling kuat.
    * **Visualisasi**: **Bar chart** yang diurutkan dari yang tertinggi ke terendah untuk menunjukkan rata-rata kekuatan mesin per merek.

Contoh hasil visualisasi: ![Contoh Hasil Visualisasi Engine Power by Brand](<Gambar/Contoh Hasil Visualisasi Engine Power by Brand.png>)
#### c. Analisis Tren Penjualan Mobil Ramah Lingkungan (2015-2023)

1.  **Definisi**: Mobil ramah lingkungan di sini adalah gabungan dari `Full hybrid`, `Plug-in hybrid`, dan `Battery electric`. Perlu membuat kolom baru yang menjumlahkan persentase ketiganya.
2.  **Analisis**:
    * **Berdasarkan Negara**: Buat **line chart** yang menunjukkan pertumbuhan persentase penjualan mobil ramah lingkungan dari tahun ke tahun untuk beberapa negara kunci (misalnya, Swedia, Belanda, Jerman).
    * **Berdasarkan Merek**: Buat **stacked bar chart** untuk melihat merek mana yang paling berkontribusi pada penjualan mobil ramah lingkungan setiap tahunnya.

Contoh hasil visualisasi berdasarkan negara: ![Visualisasi Tren Penjualan Mobil Ramah Lingkungan di 3 Negara Teratas](<Gambar/Visualisasi Tren Penjualan Mobil Ramah Lingkungan di 3 Negara Teratas.png>)

Contoh hasil visualisasi berdasarkan brand: ![Visualisasi Berdasarkan Brand](<Gambar/Visualisasi Berdasarkan Brand.png>)

#### d. Prediksi (Forecast) Penjualan untuk Tahun 2024

* **Tujuan**: Memperkirakan total penjualan (`total new sales/registrations`) untuk setiap negara di tahun 2024.
* **Metode**:
    * **Model Sederhana**: Menggunakan **Regresi Linear** berdasarkan data tren dari 2015-2023. Sumbu X adalah Tahun, dan Sumbu Y adalah Total Penjualan. Model ini akan menghasilkan garis tren yang bisa diekstrapolasi ke tahun 2024.
    * **Model Time Series**: Untuk hasil yang lebih canggih, bisa menggunakan model seperti ARIMA atau Prophet, tetapi regresi linear adalah titik awal yang baik.

##### Praktek Pembuatan Model
Contoh model yang digunakan disini adalah model sederhana, yaitu Polynomial Regression, karena pola dari peningkatan Total Sales melengkung. Berikut adalah potongan kodenya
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
        model_type = "Stagnan (1 data)"
    elif len(group) == 2:
        
        model = LinearRegression().fit(X, y)
        pred_2024 = model.predict([[2024]])[0]
        model_type = "Linear (2 data)"
    else:
        
        poly = PolynomialFeatures(degree=2)
        X_poly = poly.fit_transform(X)
        model = LinearRegression().fit(X_poly, y)
        pred_2024 = model.predict(poly.transform([[2024]]))[0]
        model_type = "Polynomial (degree 2)"

    
    pred_2024 = max(0, pred_2024)

    predictions.append({
        "Country": country,
        "Prediksi 2024": pred_2024,
        "Model": model_type,
        "Data Tersedia": len(group)
    })

    
    if len(group) > 1:
        plt.figure(figsize=(6,4))
        plt.scatter(X, y, label="Data Historis", color='blue', s=60)
        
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
            plt.plot(X_plot, y_plot, 'r--', label="Tren Kuadratik")
        
        plt.scatter(2024, pred_2024, color='green', marker='X', s=120, label="Prediksi 2024")
        plt.title(f"{country} — {model_type}")
        plt.xlabel("Tahun"); plt.ylabel("Total Sales"); plt.legend(); plt.grid(True)
        plt.show()


hasil = pd.DataFrame(predictions).sort_values("Prediksi 2024", ascending=False)
print("HASIL PREDIKSI 2024:")
print(hasil.to_string(index=False, float_format='{:,.0f}'.format))
```
Berikut adalah contoh hasil prediksinya: ![Hasil Prediksi Polynomial](<Gambar/Hasil Prediksi Polynomial.png>)

---

## 8. Menyusun Laporan Hasil Analisis

Langkah terakhir adalah mengkomunikasikan temuan kita. Sebuah analisis yang bagus tidak akan berguna jika tidak dapat dipahami oleh orang lain.

#### a. Susun Dokumentasi Laporan Sesuai Panduan

Laporan yang baik harus berisi:
1.  **Ringkasan Eksekutif (Executive Summary)**: Poin-poin temuan utama secara singkat di awal.
2.  **Pendahuluan**: Latar belakang masalah dan tujuan analisis.
3.  **Metodologi**: Penjelasan singkat tentang sumber data, tools yang digunakan, dan langkah-langkah analisis yang dilakukan.
4.  **Hasil dan Pembahasan**: Sajikan visualisasi data dan jelaskan wawasan yang ditemukan. Misalnya, "Penjualan mobil listrik di Swedia menunjukkan pertumbuhan eksponensial, meningkat dari X% di 2015 menjadi Y% di 2023."
5.  **Prediksi**: Tampilkan hasil forecast untuk tahun 2024 beserta asumsi yang digunakan.
6.  **Kesimpulan dan Rekomendasi**: Ringkas kembali temuan utama dan berikan rekomendasi bisnis berdasarkan data.

Ingat, ceritakan sebuah **cerita (storytelling)** dengan data. Buat audiens mengerti tidak hanya *apa* yang ditemukan, tetapi juga *mengapa* itu penting.

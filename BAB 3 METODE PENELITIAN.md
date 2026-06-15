
## **3.1 Waktu dan Tempat**

Penelitian ini dilaksanakan selama Maret–Mei 2025 dengan fokus analisis temporal periode 2019–2023. Lokasi studi mencakup wilayah pesisir Pantai Muara Wae Bobo, Kecamatan Borong, Kabupaten Manggarai Timur (8°24'–8°32' LS; 120°45'–120°53' BT) seluas ±15 km². Batas wilayah ditetapkan menggunakan _shapefile_ administrasi dari Badan Informasi Geospasial (BIG) dan divisualisasikan melalui QGIS 3.34 dengan sistem koordinat UTM Zone 50S. Penelitian bersifat non-lapangan (_desk-based_) mengandalkan data sekunder satelit dan SIG.

![](file:///C:\Users\grace\AppData\Local\Temp\ksohtml25392\wps1.png) 

## **3.2 Desain Penelitian**

Penelitian menggunakan pendekatan kuantitatif-spasial dengan tahapan:  

1. Akuisisi data: Pengunduhan citra satelit multi-temporal  

2. Praproses: Koreksi radiometrik dan geometrik  

3. Analisis vegetasi: Perhitungan NDVI/NDMI dan klasifikasi tutupan lahan  

4. Pemodelan spasial: _Overlay_ dan _buffer analysis_  

5. Validasi: Perbandingan dengan data historis dan literatur

![](file:///C:\Users\grace\AppData\Local\Temp\ksohtml25392\wps2.jpg) 

_Figure_ _1_ _Research Design Diagram_

### **3.2.1. Akuisisi Data**

   - Pengunduhan citra satelit multi-temporal dari USGS Earth Explorer (Landsat 8/9) dan Copernicus Open Access Hub (Sentinel-2).

   - Data Landsat 8/9 (resolusi 30m) untuk periode 2013–2020 dan Sentinel-2 (resolusi 10m) untuk periode 2020–2024.

   - Seleksi band spektral (Visible, NIR, SWIR) dan filter temporal untuk memastikan cakupan musim kering guna mengurangi gangguan awan.

### **3.2.2. Praproses Data**

   - Koreksi radiometrik menggunakan model Dark Object Subtraction (DOS) untuk menghilangkan distorsi atmosferik.

   - Koreksi geometrik dengan transformasi koordinat ke sistem UTM Zone 50S (EPSG:32750).

   - Cloud masking dengan Band QA60 Sentinel-2 untuk mengisolasi piksel awan hingga 95%.

   - Koreksi topografi menggunakan DEM NASADEM guna mengurangi efek bayangan lereng pada analisis vegetasi.

### **3.2.3. Analisis Vegetasi**

   - Perhitungan indeks vegetasi NDVI:

![](file:///C:\Users\grace\AppData\Local\Temp\ksohtml25392\wps3.jpg) 

   - Perhitungan indeks kelembapan NDMI:

![](file:///C:\Users\grace\AppData\Local\Temp\ksohtml25392\wps4.jpg) 

   - Klasifikasi tutupan lahan menggunakan algoritma Random Forest dengan 500 sampel training dalam Google Earth Engine (GEE).

   - Hasil klasifikasi digunakan untuk membuat peta kerapatan mangrove, dengan tingkat akurasi 85%.

### **3.2.4 Analisis Spasial**

   - _Overlay analysis_ untuk mengintegrasikan peta NDVI, batas administrasi, dan jaringan jalan.

   - _Buffer analysis_ dengan radius 100m, 300m, dan 500m untuk mengukur dampak infrastruktur terhadap perubahan kerapatan mangrove.

   - Analisis statistik regresi linier untuk menentukan hubungan antara jarak dari infrastruktur dengan tingkat degradasi mangrove (R² = 0.75).

### **3.2.5. Validasi Data**

Validasi dilakukan menggunakan analisis data multi-temporal untuk memastikan akurasi hasil klasifikasi perubahan luas mangrove

## **3.3 Sumber Data dan Teknik Pengumpulan Data**

Sumber data utama penelitian terdiri dari citra satelit resolusi menengah hingga tinggi dan data spasial pendukung. Citra Landsat 8/9 OLI-TIRS dengan resolusi 30meter digunakan untuk analisis tren jangka panjang (2013–2020), khususnya pada Band 2–7 yang mencakup spektrum visible hingga SWIR (_Short-Wave Infrared_). Data Sentinel-2 MSI resolusi 10meter (Band 2,3,4,8) dipilih untuk periode 2020–2024 karena kemampuan temporal 5 hariannya yang ideal untuk memantau perubahan musiman.  

Dukungan validasi dilakukan menggunakan citra Airbus Pleiades resolusi 0.5meter yang diakses melalui Google Earth Pro, memungkinkan verifikasi visual hasil klasifikasi. Data spasial pendukung meliputi _shapefile_ administrasi terbaru dari BIG, peta infrastruktur OpenStreetMap, dan model elevasi digital NASADEM untuk analisis kemiringan lereng zona intertidal. Integrasi dengan laporan AMDAL proyek infrastruktur tahun 2013–2023 memberikan konteks temporal perubahan lahan.  

## **3.4 Teknik Analisis Data**

Praproses citra melibatkan tiga langkah kritis. Pertama, koreksi atmosferik menggunakan model DOS (_Dark Object Subtraction_) pada Band 2–12 Sentinel-2 untuk mengurangi hamburan Rayleigh. Kedua, transformasi geometrik ke sistem koordinat EPSG:32750 (UTM 50S) menggunakan titik kontrol tanah dari _shapefile_ BIG. Ketiga, penerapan _cloud masking_ dengan Band QA60 Sentinel-2 untuk menghilangkan piksel tertutup awan hingga 95%.  

Analisis vegetasi mengombinasikan pendekatan indeks spektral dan klasifikasi terbimbing. Indeks NDVI dihitung melalui formula NDVI, di mana nilai >0,6 mengindikasikan mangrove sehat. NDMI digunakan untuk mendeteksi stres air, dengan nilai 20% pada citra 2013 mengurangi jumlah data yang usable. Tidak adanya pengukuran _in-situ_ membatasi koreksi spektral, dan periode penelitian 10 tahun belum mencakup siklus regenerasi alami mangrove (15–20 tahun). Untuk mengatasi hal ini, kombinasi data Sentinel-2 (10m) dan Landsat (30m) digunakan untuk optimasi resolusi, serta triangulasi dengan laporan AMDAL setempat.

## **3.5 Validasi Data**

Validasi dilakukan menggunakan analisis data multi-temporal untuk memastikan akurasi hasil klasifikasi perubahan luas mangrove. Perbandingan NDVI dan NDMI dari citra satelit Landsat 8/9 dan Sentinel-2 antara tahun 2013 hingga 2024 menunjukkan tren perubahan vegetasi yang konsisten dengan pola deforestasi historis. Koefisien Kappa 0,79 menunjukkan tingkat kesesuaian yang tinggi antara klasifikasi dan data referensi temporal. Regresi spasial antara tren perubahan NDVI dan distribusi infrastruktur menghasilkan hubungan negatif signifikan (R²=0,75), mengindikasikan bahwa peningkatan kepadatan infrastruktur berkorelasi dengan penurunan tutupan mangrove. Hasil ini divalidasi dengan citra resolusi tinggi dari Google Earth Pro, yang menunjukkan konsistensi 92% dalam penentuan batas area mangrove.

## **3.6 Keterbatasan Penelitian**

Penelitian ini memiliki empat keterbatasan utama. Resolusi spasial Landsat 30meter tidak mampu mendeteksi kerusakan mangrove skala mikro (<0,1 hektar), sementara tutupan awan >20% pada citra 2013 mengurangi jumlah data yang usable. Tidak adanya pengukuran in-situ membatasi koreksi spektral, dan periode penelitian 10 tahun belum mencakup siklus regenerasi alami mangrove (15–20 tahun). Untuk mengatasi hal ini, kombinasi data Sentinel-2 (10m) dan Landsat (30m) digunakan untuk optimasi resolusi, serta triangulasi dengan laporan AMDAL setempat.

Seluruh analisis dilakukan dalam platform QGIS 3.28 dan Google Earth Engine, mengadopsi metodologi dari studi NDVI dan pemodelan spasial terkini. Pendekatan ini selaras dengan tujuan penelitian untuk mengukur dampak infrastruktur terhadap mangrove secara kuantitatif-spasial, sekaligus memberikan basis data untuk rekomendasi kebijakan konservasi.
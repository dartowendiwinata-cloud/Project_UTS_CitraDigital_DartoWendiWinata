# Project_UTS_CitraDigital_DartoWendiWinata
# README

## Penjelasan Program Filter Spasial pada Citra Digital

Program ini dibuat untuk mempelajari konsep **filter spasial** dalam pengolahan citra digital menggunakan bahasa Python dengan pustaka `scikit-image` dan `matplotlib`. Fokus utama program ini adalah penerapan berbagai jenis filter spasial seperti mean, min, median, dan max filter pada citra yang diberi noise, kemudian dilakukan evaluasi hasil menggunakan metrik PSNR dan SSIM.

### 1. Import Library

Program menggunakan beberapa library utama yaitu:

* `matplotlib.pyplot` untuk menampilkan hasil visualisasi citra.
* `numpy` untuk operasi numerik dasar.
* `skimage` (scikit-image) untuk pemrosesan citra seperti konversi tipe data, penambahan noise, penerapan filter, dan pengukuran kualitas citra.

### 2. Pengambilan dan Persiapan Citra

Program memanfaatkan citra bawaan dari `skimage.data` yaitu citra kamera dalam format grayscale.
Citra asli dikonversi menjadi tipe `float` dengan rentang nilai [0, 1] agar sesuai untuk pemrosesan lebih lanjut.

### 3. Penambahan Noise

Citra diberi gangguan (noise) menggunakan fungsi `random_noise()` dengan mode `'s&p'` (salt and pepper).
Noise ini umum digunakan untuk mensimulasikan gangguan acak pada piksel citra, seperti titik putih dan hitam yang muncul secara acak.

### 4. Penerapan Filter Spasial

Empat jenis filter diterapkan pada citra yang telah diberi noise, yaitu:

* **Mean filter:** Menghaluskan citra dengan mengambil rata-rata nilai piksel di sekitar piksel pusat.
* **Min filter:** Mengambil nilai piksel minimum di sekitar piksel pusat, berguna untuk mengurangi efek noise putih.
* **Median filter:** Mengambil nilai median dari piksel di sekitarnya, efektif untuk menghapus noise salt and pepper tanpa mengaburkan tepi citra.
* **Max filter:** Mengambil nilai piksel maksimum di sekitar piksel pusat, berguna untuk menghilangkan noise hitam.

Semua operasi filter dilakukan menggunakan fungsi `rank` dari `skimage.filters` dengan elemen struktur berbentuk cakram (`disk`) berukuran radius 3.

### 5. Evaluasi Kualitas Citra

Kualitas citra hasil filter dibandingkan dengan citra asli menggunakan dua metrik:

* **PSNR (Peak Signal-to-Noise Ratio):** Mengukur seberapa besar perbedaan antara citra asli dan citra hasil. Nilai PSNR yang lebih tinggi menunjukkan hasil yang lebih baik.
* **SSIM (Structural Similarity Index):** Mengukur kesamaan struktur antara dua citra. Nilai SSIM berada antara 0 dan 1, semakin mendekati 1 berarti semakin mirip dengan citra asli.

### 6. Visualisasi Hasil

Hasil setiap tahapan (citra asli, citra noisy, dan hasil dari masing-masing filter) ditampilkan berdampingan menggunakan `matplotlib`.
Setiap gambar diberi judul untuk mempermudah perbandingan visual antar hasil filter.

### 7. Hasil Evaluasi

Nilai PSNR dan SSIM untuk setiap hasil filter ditampilkan di terminal.
Dengan cara ini, pengguna dapat menilai filter mana yang paling efektif dalam mengurangi noise sekaligus mempertahankan kualitas citra asli.

### 8. Kesimpulan

Dari program ini, dapat dipahami bahwa filter spasial memiliki fungsi penting dalam pemrosesan citra digital.
Setiap jenis filter memiliki keunggulan dan kelemahan tergantung pada jenis noise yang ingin dihilangkan.
Secara umum, median filter memberikan hasil yang baik untuk mengatasi noise salt and pepper tanpa terlalu mengaburkan detail citra.

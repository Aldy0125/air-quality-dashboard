# Dasbor Kualitas Udara – Medan

Dasbor berbasis web untuk memvisualisasikan data indeks kualitas udara (AQI) Kota Medan secara interaktif melalui peramban.

---

## Deskripsi

Proyek ini dikembangkan sebagai bagian dari mata kuliah **Teknik Visualisasi Interaktif**.
Dasbor ini menampilkan data kualitas udara dalam bentuk tabel, ringkasan, dan grafik sehingga lebih mudah dipahami oleh pengguna.

---

## Fitur Utama

* **Grafik garis** – Menampilkan tren AQI dari waktu ke waktu
* **Grafik batang** – Membandingkan nilai AQI antarhari
* **Tabel Data** – Menampilkan data harian AQI dan suhu
* **Kartu ringkasan** – Menampilkan rata-rata dan nilai maksimum AQI
* **Tampilan Modern** – Desain bersih dengan tata letak berbasis kartu

---

## Teknologi yang Digunakan

* HTML5
* CSS3
* JavaScript (Vanilla JS)
* Chart.js

---

## Tampilan dan berkas utama

![Tampilan dasbor kualitas udara Medan](dashboard.png)

- [Halaman utama](index.html) menyusun tampilan.
- [Program JavaScript](app.js) mengolah data dan menampilkan grafik.
- [Lembar gaya](style.css) mengatur tampilan halaman.

## Cara Menjalankan

1. Salin repositori dengan Git.

```
git clone https://github.com/Aldy0125/air-quality-dashboard.git
```

2. Masuk ke folder proyek.

```
cd air-quality-dashboard
```

3. Pilih cara menjalankan aplikasi.

* Buka berkas `index.html` di peramban
* atau gunakan **Live Server** di VS Code

---

## Sumber Data

Aplikasi menyimulasikan permintaan data melalui `Promise` di JavaScript. Grafik menunjukkan data contoh yang dimuat aplikasi. Untuk mengetahui kondisi udara saat ini, pengguna memerlukan sumber data langsung.

---

## Penjelasan Visualisasi

* **Grafik garis** digunakan untuk menunjukkan tren perubahan AQI karena data bersifat deret waktu.
* **Grafik batang** digunakan untuk membandingkan nilai AQI antarhari agar perbedaan terlihat jelas secara visual.

---

## Tujuan Pembelajaran

* Memahami peran antarmuka web dalam visualisasi data
* Mengambil dan menampilkan data dari API
* Menentukan jenis grafik yang sesuai
* Mendesain dasbor yang informatif dan interaktif

---

## Pembuat

**Aldy Putra Manurung**

---

## Pengembangan Selanjutnya

Beberapa rencana pengembangan meliputi hal berikut.

* Integrasi API kualitas udara waktu nyata
* Penambahan peta interaktif (Leaflet)
* Pembaruan data secara otomatis

---

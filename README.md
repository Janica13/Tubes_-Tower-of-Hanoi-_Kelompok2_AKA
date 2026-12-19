# Tubes_-Tower-of-Hanoi-_Kelompok2_AKA
# Analisis Perbandingan Kompleksitas Waktu Algoritma Rekursif dan Iteratif pada Simulasi Pemindahan Paket Logistik Menggunakan Menara Hanoi

Tugas Besar Analisis Kompleksitas Algoritma (AKA) - Semester Ganjil 2026/2027
Program Studi S1 Informatika, Fakultas Informatika, Universitas Telkom
Dosen Pengampu: Dany Candra Febrianto, S.Kom., M.Eng.

## Anggota Kelompok 2

| Nama | NIM |
|---|---|
| Janica Prima Ginting | 109082500064 |
| Muhammad Fu'ad Nurhakim | 109082500072 |
| Dyah Imansari | 109082500130 |

## Deskripsi

Aplikasi website yang membandingkan running time algoritma **iteratif** dan **rekursif**
untuk persoalan Menara Hanoi. Persoalan ini dipakai untuk memodelkan pemindahan paket
logistik antar tiga area: penerimaan (A), sortir sementara (B), dan keberangkatan (C).
Konteks data merujuk pada Amazon Delivery Dataset (Kaggle).

Jumlah langkah minimum untuk n paket adalah 2^n - 1, sehingga kedua algoritma
berkompleksitas waktu O(2^n).

## Fitur

1. Antarmuka utama
2. Pilihan algoritma: iteratif, rekursif, atau keduanya
3. Input ukuran masukan (n awal, n akhir, kelipatan; n = 1 sampai 30)
4. Tabel perbandingan running time iteratif vs rekursif (dengan ekspor CSV)
5. Grafik running time (skala linear atau logaritmik)

Tambahan: validasi hasil (aturan Menara Hanoi dan jumlah langkah) serta contoh urutan
langkah untuk n kecil.

## Cara Menjalankan

1. Unduh atau clone repository ini.
2. Buka file `index.html` di browser (Chrome, Edge, atau Firefox). Tidak perlu instalasi.
3. Atur algoritma dan rentang n, lalu klik **Jalankan Pengujian**.

Versi online (GitHub Pages): _tempelkan tautan di sini jika sudah diaktifkan_

Catatan: n di atas 27 dapat memakan waktu beberapa detik hingga puluhan detik per algoritma,
karena jumlah langkah tumbuh eksponensial (n = 30 berarti 1.073.741.823 langkah).

## Algoritma

**Rekursif.** Pindahkan n-1 paket ke tiang transit, pindahkan paket terbesar ke tiang
tujuan, lalu pindahkan n-1 paket dari tiang transit ke tiang tujuan.
Relasi rekurens: T(n) = 2T(n-1) + 1, sehingga T(n) = 2^n - 1 = Theta(2^n).

**Iteratif.** Satu perulangan sebanyak 2^n - 1 langkah. Pasangan tiang ditentukan oleh
i mod 3 (jika n genap, peran tiang transit dan tujuan ditukar), lalu paket yang lebih kecil
dipindahkan ke tiang lawannya. Setiap iterasi O(1), total Theta(2^n).

Kedua algoritma benar-benar menjalankan pemindahan cakram dan memeriksa aturan
(hanya satu paket per langkah, paket besar tidak di atas paket kecil), bukan sekadar
menghitung rumus 2^n - 1.

## Struktur Repository

```
.
├── index.html   # aplikasi (HTML + CSS + JavaScript dalam satu file)
└── README.md
```

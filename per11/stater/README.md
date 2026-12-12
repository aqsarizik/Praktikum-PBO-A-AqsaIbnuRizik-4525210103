# Sistem Perpustakaan — Praktikum PBO Pertemuan 11

Dokumentasi ini menjelaskan project Sistem Perpustakaan yang dikerjakan menggunakan **Java** dan **PHP**. Kedua versi dijalankan melalui terminal dan memiliki fitur pengelolaan buku, anggota, serta peminjaman.

## Identitas Praktikan

| Keterangan | Data |
|---|---|
| Nama | Aqsa Ibnu Rizik |
| NPM | 4525210103 |
| Kelas | A |
| Mata Kuliah | Praktikum Pemrograman Berbasis Objek |
| Pertemuan | 11 |



## Teknologi yang Digunakan

| Teknologi | Keterangan |
|---|---|
| Java | JDK 25 |
| Maven | Mengelola proses build dan dependency pada project Java |
| JUnit 5 | Pengujian unit pada Java |
| PHP | PHP 8.4 |
| Composer | Mengelola dependency dan autoload pada PHP |
| PHPUnit | Pengujian unit pada PHP |

## Fitur Program

1. **Tambah buku** — memasukkan nomor/ISBN buku, judul, dan jumlah eksemplar.
2. **Tambah anggota** — mendaftarkan ID anggota ke dalam sistem.
3. **Peminjaman buku** — memproses peminjaman setelah data anggota dan buku diperiksa.
4. **Validasi peminjaman** — menolak transaksi jika anggota tidak terdaftar, buku tidak ditemukan, stok habis, atau batas peminjaman tercapai.
5. **Pengolahan koleksi** — menampilkan buku berdasarkan kondisi tertentu, mengambil data yang diperlukan, dan mengelompokkan data.
6. **Ekspor laporan** — menyimpan daftar buku, stok, dan status ketersediaan ke file `laporan_buku.txt`.

## Struktur Folder

```text
stater/
├── README.md
├── java/
│   ├── pom.xml
│   ├── run.bat
│   └── src/
│       ├── main/java/id/ac/univpancasila/perpustakaan/
│       │   ├── Main.java
│       │   ├── exception/
│       │   ├── model/
│       │   ├── repository/
│       │   ├── service/
│       │   └── util/
│       └── test/java/id/ac/univpancasila/perpustakaan/
│           └── repository/
├── php/
│   ├── composer.json
│   ├── composer.lock
│   ├── main.php
│   ├── src/
│   │   ├── exception/
│   │   ├── Model/
│   │   ├── Service/
│   │   └── Util/
│   └── tests/
└── sesi-11/
```

## Penerapan Materi PBO

### 1. Java

- **Generics:** `Repository<T>` dapat menyimpan objek dengan tipe yang ditentukan saat repository dibuat.
- **Map:** data disimpan menggunakan pasangan kunci dan nilai sehingga objek dapat dicari berdasarkan ID/nomor induk.
- **Optional:** method `cariById()` mengembalikan `Optional<T>` untuk menunjukkan bahwa data yang dicari bisa tersedia atau tidak ditemukan.
- **Collections dan Stream:** repository menyediakan operasi `filter()`, `map()`, dan `kelompokkan()` untuk mengolah data.
- **Exception khusus:** kesalahan pada proses perpustakaan ditangani menggunakan exception domain, misalnya buku tidak ditemukan atau batas peminjaman terlampaui.
- **Unit test:** `RepositoryTest` memeriksa penyimpanan, pencarian, penghapusan, validasi, dan beberapa perilaku repository.

### 2. PHP

- **Composer autoload PSR-4:** namespace `Perpustakaan\` diarahkan ke folder `src/`.
- **Typed collection:** `KoleksiBuku` menyimpan objek `Buku` dan menerapkan `IteratorAggregate` serta `Countable`.
- **Operasi koleksi:** tersedia method `filter()`, `map()`, `jumlahkan()`, dan `kelompokkan()`.
- **Exception khusus:** exception perpustakaan dibuat berdasarkan kelas induk `PerpustakaanException`.
- **Unit test:** `KoleksiBukuTest` memeriksa pencarian, filter, pemetaan data, perhitungan jumlah, dan penanganan kondisi buku yang tidak ditemukan.



## Alur Penggunaan

Saat aplikasi Java dijalankan, program menampilkan demo pengolahan koleksi kemudian membuka menu utama. Pilihan menu yang tersedia adalah:

| Pilihan | Fungsi |
|---|---|
| 1 | Tambah Buku |
| 2 | Tambah Anggota |
| 3 | Pinjam Buku |
| 0 | Keluar dan membuat laporan |

Pada versi PHP, contoh transaksi peminjaman dan pengolahan koleksi ditampilkan melalui `main.php`. Program juga membuat atau memperbarui file `laporan_buku.txt` di folder PHP.

## Pengujian java & php

# Hasil java
![main Java](https://github.com/aqsarizik/Praktikum-PBO-A-AqsaIbnuRizik-4525210103/blob/main/per11/stater/ss%20run%20dan%20main/main-java.png)
# Output
![main Java](https://github.com/aqsarizik/Praktikum-PBO-A-AqsaIbnuRizik-4525210103/blob/main/per11/stater/ss%20run%20dan%20main/output-java.png)

# Hasil php
![main Java](https://github.com/aqsarizik/Praktikum-PBO-A-AqsaIbnuRizik-4525210103/blob/main/per11/stater/ss%20run%20dan%20main/main-java.png)
# Output
![main Java](https://github.com/aqsarizik/Praktikum-PBO-A-AqsaIbnuRizik-4525210103/blob/main/per11/stater/ss%20run%20dan%20main/output-php.png)

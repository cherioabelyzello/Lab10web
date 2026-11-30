# Praktikum 10 Pemrograman Web — PHP OOP & Framework Modular

## Informasi Praktikan
- **Nama Lengkap:** Cheerio Abelyzello Martines
- **NIM:** 312510241
- **Mata Kuliah:** Pemrograman Web
- **Program Studi:** Teknik Informatika — Universitas Pelita Bangsa

---

## Ringkasan Proyek
Repositori `Lab10Web` merupakan dokumentasi dan implementasi hasil praktikum Pemrograman Web yang berfokus pada penerapan konsep **Object-Oriented Programming (OOP)** menggunakan bahasa pemrograman PHP. Proyek ini disusun secara bertahap mulai dari pengenalan dasar kelas dan objek, pembuatan komponen pembantu (*helper class*) untuk formulir dan basis data, hingga penggabungan seluruh komponen ke dalam arsitektur aplikasi web modular berbasis pola *Front Controller* dan *URL Rewrite*.

---

## Teknologi & Lingkungan Pengembangan
- **Bahasa Pemrograman:** PHP (Native OOP)
- **Antarmuka Web:** HTML5 & CSS3
- **Sistem Manajemen Basis Data:** MySQL / MariaDB (MySQLi Extension)
- **Web Server & Paket Lingkungan Lokal:** XAMPP (Apache & MySQL)
- **Code Editor & Version Control:** Visual Studio Code, Git, dan GitHub

---

## Struktur Lengkap Direktori Proyek
```text
Lab10Web/
├── integrasi_oop/
│   ├── class/
│   │   ├── Database.php
│   │   └── Form.php
│   ├── module/
│   │   ├── artikel/
│   │   │   ├── hapus.php
│   │   │   ├── index.php
│   │   │   ├── tambah.php
│   │   │   └── ubah.php
│   │   └── kategori/
│   │       ├── index.php
│   │       ├── tambah.php
│   │       └── ubah.php
│   ├── template/
│   │   ├── footer.php
│   │   ├── header.php
│   │   └── sidebar.php
│   ├── .htaccess
│   ├── config.php
│   └── index.php
├── latihan1_oop/
│   └── mahasiswa.php
├── latihan2_oop/
│   ├── class/
│   │   ├── Database.php
│   │   └── Form.php
│   ├── form_input.php
│   └── proses.php
├── latihan3_oop/
│   ├── config.php
│   ├── hapus_user.php
│   └── uji_database.php
├── pengayaan/
│   ├── form_artikel.php
│   └── produk.php
└── README.md
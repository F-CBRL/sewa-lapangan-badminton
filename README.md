# Dokumentasi Instalasi Project Laravel

## 1. Deskripsi Project

Project ini merupakan aplikasi berbasis web yang dikembangkan menggunakan framework Laravel. Dokumentasi ini menjelaskan langkah-langkah instalasi dan konfigurasi project agar dapat dijalankan di lingkungan lokal.

## 2. Persyaratan Sistem

Sebelum melakukan instalasi, pastikan perangkat telah memiliki aplikasi berikut:

- PHP sesuai versi Laravel yang digunakan.
- Composer.
- MySQL atau MariaDB.
- Web server lokal, seperti XAMPP.
- Git (opsional, jika project diambil dari repository).

## 3. Cara Instalasi

### Langkah 1: Clone atau Download Project

Jika project tersedia di GitHub, jalankan perintah berikut pada terminal:

```bash
git clone https://github.com/F-CBRL/sewa-lapangan-badminton.git
```

Masuk ke folder project:

```bash
cd sewa-lapangan-badminton
```

Jika project sudah tersedia di komputer, buka terminal pada folder project tersebut.

### Langkah 2: Install Dependency Laravel

Jalankan perintah berikut untuk menginstal seluruh dependency yang dibutuhkan:

```bash
composer install
```

Tunggu hingga proses instalasi selesai.

### Langkah 3: Konfigurasi File Environment

Salin file `.env.example` menjadi `.env`.

Pada Windows, jalankan:

```bash
copy .env.example .env
```

Pada Linux atau macOS, jalankan:

```bash
cp .env.example .env
```

File `.env` digunakan untuk mengatur konfigurasi aplikasi, seperti database dan lingkungan pengembangan.

### Langkah 4: Generate Application Key

Jalankan perintah berikut:

```bash
php artisan key:generate
```

Perintah ini akan menghasilkan application key yang digunakan Laravel untuk kebutuhan keamanan aplikasi.

### Langkah 5: Membuat Database

1. Jalankan XAMPP.
2. Aktifkan Apache dan MySQL.
3. Buka phpMyAdmin melalui browser:

   `http://localhost/phpmyadmin`

4. Buat database baru sesuai nama database project.

Contoh nama database:

```text
db_project_laravel
```

### Langkah 6: Konfigurasi Database

Buka file `.env`, kemudian sesuaikan konfigurasi database dengan database yang telah dibuat.

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=db_project_laravel
DB_USERNAME=root
DB_PASSWORD=
```

Jika database menggunakan username atau password yang berbeda, sesuaikan dengan konfigurasi MySQL masing-masing.

### Langkah 7: Menjalankan Migration

Jalankan perintah berikut untuk membuat tabel database berdasarkan file migration:

```bash
php artisan migrate
```

Jika project menyediakan data awal melalui seeder, jalankan:

```bash
php artisan db:seed
```

Atau jalankan migration dan seeder sekaligus:

```bash
php artisan migrate --seed
```

### Langkah 8: Menjalankan Project

Jalankan server Laravel menggunakan perintah:

```bash
php artisan serve
```

Jika berhasil, aplikasi dapat diakses melalui browser pada alamat:

`http://127.0.0.1:8000`

## 4. Perintah Tambahan

Jika project menggunakan file storage Laravel, jalankan:

```bash
php artisan storage:link
```

Jika terjadi masalah cache konfigurasi, jalankan:

```bash
php artisan optimize:clear
```

## 5. Troubleshooting

### Error Database Connection

Pastikan:
- MySQL sudah aktif.
- Nama database pada file `.env` sudah benar.
- Username dan password database sesuai.

### Error Application Key

Jalankan kembali:

```bash
php artisan key:generate
```

### Error Dependency

Jika dependency belum terinstal, jalankan:

```bash
composer install
```

### Error Migration

Pastikan database sudah dibuat dan konfigurasi pada file `.env` sudah sesuai.

## 6. Menjalankan Kembali Project

Setelah instalasi selesai, setiap kali ingin menjalankan project:

1. Aktifkan MySQL melalui XAMPP.
2. Buka terminal pada folder project.
3. Jalankan:

```bash
php artisan serve
```

4. Buka browser dan akses:

`http://127.

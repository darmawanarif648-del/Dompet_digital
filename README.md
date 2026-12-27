<div align="center">

# Dompet Arif

Aplikasi web dompet digital pribadi (*personal finance tracker*) *mobile-first* berbasis **Laravel 13**, **PHP 8.3+**, **Tailwind CSS**, dan **Alpine.js**.  
Dilengkapi pencatatan suara Bahasa Indonesia (*Web Speech API*), kompresi & pemindaian foto struk (*Google Gemini 1.5 Flash* opsional), pemantauan anggaran bulanan, dan ekspor CSV siap Excel.

![PHP](https://img.shields.io/badge/PHP-%5E8.3-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Alpine.js](https://img.shields.io/badge/Alpine.js-3-8BC0D0?style=flat-square&logo=alpinedotjs&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)
![PHPUnit](https://img.shields.io/badge/PHPUnit-12-3C9CD7?style=flat-square&logo=phpunit&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-10B981?style=flat-square)

</div>

---

## Daftar Isi

- [Tampilan Aplikasi](#tampilan-aplikasi)
- [Arsitektur & Alur Kerja](#arsitektur--alur-kerja)
- [Fitur Utama](#fitur-utama)
- [Aturan Parser Suara Bahasa Indonesia](#aturan-parser-suara-bahasa-indonesia)
- [Alur Foto Struk & OCR Modular](#alur-foto-struk--ocr-modular)
- [Tech Stack](#tech-stack)
- [Struktur Proyek](#struktur-proyek)
- [Skema Database (ERD)](#skema-database-erd)
- [Daftar Endpoint & Kontrak API](#daftar-endpoint--kontrak-api)
- [Aturan Validasi Input](#aturan-validasi-input)
- [Prasyarat Lingkungan](#prasyarat-lingkungan)
- [Instalasi & Setup Lokal](#instalasi--setup-lokal)
- [Referensi Variabel Environment (`.env`)](#referensi-variabel-environment-env)
- [Akun Demo & Rincian Data Seeder](#akun-demo--rincian-data-seeder)
- [Uji Mikrofon & Kamera di HP (HTTPS)](#uji-mikrofon--kamera-di-hp-https)
- [Pengujian Otomatis & Standar Kode](#pengujian-otomatis--standar-kode)
- [Deployment Produksi](#deployment-produksi)
- [Troubleshooting & FAQ](#troubleshooting--faq)
- [Status Fitur & Roadmap](#status-fitur--roadmap)
- [Lisensi](#lisensi)

---

## Tampilan Aplikasi

Saat ini repositori belum menyertakan file gambar screenshot. Bagian ini disiapkan agar Anda dapat menampilkan tangkapan layar aplikasi langsung di halaman utama GitHub.

> **Rekomendasi Screenshot** — Simpan gambar pada folder `docs/screenshots/` (format `.png` atau `.webp`, lebar mobile sekitar `390–480px`), lalu aktifkan kembali blok tabel di bawah:
> - `login.png` — Halaman login & register Bahasa Indonesia
> - `dashboard.png` — Kartu saldo utama, tombol Suara & Foto Struk, serta ringkasan anggaran
> - `modal-transaksi.png` — Form tambah/edit transaksi (termasuk pratinjau foto struk)
> - `riwayat-filter.png` — Riwayat transaksi, filter bulan/kategori, dan tombol ekspor CSV

<!--
Aktifkan tabel ini setelah gambar ditambahkan ke docs/screenshots/

| Login | Dashboard | Form Transaksi | Riwayat & Filter |
| :---: | :---: | :---: | :---: |
| ![Login](docs/screenshots/login.png) | ![Dashboard](docs/screenshots/dashboard.png) | ![Form Transaksi](docs/screenshots/modal-transaksi.png) | ![Riwayat](docs/screenshots/riwayat-filter.png) |
-->

---

## Arsitektur & Alur Kerja

Diagram berikut dirender otomatis oleh GitHub untuk menggambarkan alur pencatatan transaksi dari tiga sumber (`manual`, `voice`, `camera`):

```mermaid
flowchart TD
    User([Pengguna di Browser / HP]) --> Dashboard[Dashboard Mobile-First]

    Dashboard --> Manual[Catat Manual]
    Dashboard --> Voice[Tombol Suara]
    Dashboard --> Camera[Tombol Foto Struk]

    Manual --> Modal[Modal Form Transaksi]
    Modal --> Store[POST /transactions]

    Voice --> Speech[Web Speech API id-ID]
    Speech --> Parser[parseIndonesianVoice]
    Parser -->|Nominal terdeteksi| Store
    Parser -->|Nominal belum jelas| Modal

    Camera --> Canvas["HTML5 Canvas Compress (max 1200px, JPEG 0.7)"]
    Canvas --> Scan["POST /transactions/scan-receipt"]
    Scan --> Reader{"ReceiptReader Driver"}
    Reader -->|RECEIPT_READER=null| NullDriver[NullReceiptReader]
    Reader -->|RECEIPT_READER=ai| AiDriver["AiReceiptReader (Gemini 1.5 Flash)"]
    NullDriver --> Modal
    AiDriver --> Modal

    Store --> DB[("Database: transactions & budgets")]
    Scan --> Storage[("storage/app/public/receipts/user_id")]
```

---

## Fitur Utama

### 1. Dashboard & Saldo Utama
- **Kartu saldo utama** bergradasi hijau–teal (`#0f9d78` → `#0b6e86`) dengan kalkulasi otomatis `Total Pemasukan - Total Pengeluaran` dari seluruh histori transaksi pengguna.
- **Ringkasan bulan berjalan**: menampilkan total **Masuk Bulan Ini** dan **Keluar Bulan Ini**.
- **Format Rupiah konsisten**: tanpa desimal (contoh: `Rp25.000`, `Rp1.250.000`) menggunakan Blade directive `@rupiah(...)` yang memanggil [`CurrencyHelper::rupiah()`](app/Helpers/CurrencyHelper.php).
- **Onboarding saldo awal**: modal **Selamat Datang** muncul otomatis jika pengguna baru belum memiliki satu pun transaksi, dengan tombol **Lewati untuk sekarang**.
- **Desain *mobile-first***: lebar konten utama maksimal `480px` di tengah layar, font **Plus Jakarta Sans**, notifikasi *toast* & *flash status* otomatis hilang dalam 4 detik, serta dukungan mode gelap (`prefers-color-scheme`) melalui class `dark:` Tailwind CSS.

### 2. Pencatatan Suara Cerdas (*Web Speech API*)
- Menggunakan `SpeechRecognition` / `webkitSpeechRecognition` dengan locale `id-ID`, `continuous: false`, `interimResults: false`.
- Tombol **Suara** berubah merah berkedip (*pulsing*) dengan teks `Mendengarkan...` selama merekam.
- Jika browser tidak mendukung Web Speech API atau izin mikrofon ditolak, aplikasi menampilkan peringatan yang jelas.
- Bila nominal berhasil diekstrak, transaksi langsung dikirim via `fetch` (`POST /transactions`, `source: "voice"`), menampilkan *toast*, lalu memuat ulang dashboard. Bila nominal tidak terdeteksi, modal form terbuka otomatis dengan jenis, keterangan, dan kategori yang sudah terisi.

### 3. Foto Struk Belanja & OCR Modular
- Terhubung langsung ke kamera belakang ponsel (`accept="image/*" capture="environment"`) atau pemilih file di desktop.
- Gambar dikompresi di browser sebelum diunggah sehingga hemat kuota dan lebih cepat dikirim ke server.
- Foto struk tersimpan terisolasi per pengguna di `storage/app/public/receipts/{user_id}/`, otomatis dihapus saat transaksi dihapus atau foto diganti.
- Thumbnail pratinjau tampil di dalam modal tambah/edit transaksi; pada daftar riwayat tampil tombol **ikon gambar** untuk membuka pratinjau *lightbox*.

### 4. Monitoring Anggaran Bulanan (Budgeting)
- 6 kategori pengeluaran standar: `Makan & Minum`, `Transportasi`, `Belanja`, `Tagihan`, `Hiburan`, dan `Lainnya` (ditambah `Pemasukan` untuk transaksi masuk).
- Limit anggaran bulanan per kategori diatur melalui modal **Atur Limit** (`POST /budgets`) dan disimpan dengan `updateOrCreate` (unik per `user_id` + `category`).
- *Progress bar* menampilkan proporsi pengeluaran kategori terhadap total pengeluaran bulan berjalan (`percentage`).
- Warna *progress bar* berubah merah dan muncul indikator peringatan berkedip `⚠️ Terpakai X% (Mendekati/Lewat Batas!)` ketika pemakaian terhadap limit anggaran mencapai **≥ 80%**.

### 5. Riwayat Transaksi, Filter, CRUD & Ekspor CSV
- CRUD penuh: tambah manual, edit transaksi (termasuk ganti foto struk), dan hapus dengan dialog konfirmasi.
- Transaksi non-manual menampilkan badge kecil sumber pencatatan (`voice` atau `camera`).
- Paginasi **10 transaksi per halaman** dengan query filter tetap terjaga (`withQueryString()`).
- Filter berdasarkan **Bulan** (`YYYY-MM`) dan **Kategori** (termasuk `Pemasukan`).
- **Ekspor CSV** mengikuti filter aktif dan menyertakan **UTF-8 BOM** (`\xEF\xBB\xBF`) agar karakter & kolom terbaca rapi di Microsoft Excel.
  - Format nama file: `transaksi_dompet_arif_YYYYMMDD_His.csv`
  - Header kolom: `ID`, `Tanggal & Waktu`, `Jenis`, `Kategori`, `Keterangan`, `Nominal (Rp)`, `Sumber`, `Ada Struk`
  - Contoh isi:
    ```csv
    ID,"Tanggal & Waktu",Jenis,Kategori,Keterangan,"Nominal (Rp)",Sumber,"Ada Struk"
    3,"2026-10-08 12:30:00",Pengeluaran,"Makan & Minum","Makan Siang Nasi Padang",35000,voice,Tidak
    6,"2026-10-10 19:45:00",Pengeluaran,Belanja,"Belanja Supermarket Bulanan",450000,camera,Ya
    ```

### 6. Autentikasi, Profil & Keamanan
- Autentikasi lengkap dari **Laravel Breeze**: register, login, *remember me*, lupa/reset kata sandi, verifikasi email, konfirmasi kata sandi, ubah password, dan logout (halaman login & register sudah berbahasa Indonesia).
- Pengelolaan akun di `/profile`: perbarui nama/email, perbarui kata sandi, dan hapus akun.
- Isolasi data ketat antar-pengguna melalui [`TransactionPolicy`](app/Policies/TransactionPolicy.php): akses `view`, `update`, atau `delete` transaksi milik pengguna lain akan ditolak dengan HTTP `403 Forbidden`.
- Proteksi CSRF otomatis pada seluruh form Blade dan request `fetch()` melalui meta tag `csrf-token`.

---

## Aturan Parser Suara Bahasa Indonesia

Fungsi `parseIndonesianVoice()` di [`dashboard.blade.php`](resources/views/dashboard.blade.php) bekerja dengan urutan evaluasi berikut:

### 1. Deteksi Jenis Transaksi (`type`)
Jika teks ucapan mengandung salah satu kata kunci di bawah, transaksi diklasifikasikan sebagai **`in` (Pemasukan)** dan kategori otomatis diset ke `Pemasukan`. Jika tidak ada yang cocok, diklasifikasikan sebagai **`out` (Pengeluaran)**.

```text
gaji | terima | masuk | tambah saldo | top up | bonus | dapat | pemasukan | cair
```

### 2. Ekstraksi Nominal (`amount`)
Dievaluasi secara berurutan dari regex pertama yang cocok:

| Prioritas | Pola Regex | Contoh Input | Hasil `amount` |
| :---: | --- | --- | ---: |
| 1 | `/(\d+(?:[.,]\d+)?)\s*(?:juta\|jt)/i` | `1,5 juta`, `2 jt` | `1500000`, `2000000` |
| 2 | `/(\d+(?:[.,]\d+)?)\s*(?:ribu\|rb\|k)/i` | `25 ribu`, `50rb`, `15k` | `25000`, `50000`, `15000` |
| 3 | `/(?:rp\.?\s*)?(\d{1,3}(?:\.\d{3})+\|\d+)/i` | `Rp25.000`, `50000` *(syarat nilai `> 100`)* | `25000`, `50000` |

### 3. Pembersihan Keterangan (`description`)
Potongan nominal dihapus dari kalimat, lalu kata sambung umum (`sebesar`, `seharga`, `sejumlah`, `buat`, `untuk`, `beli`, `bayar`) dibuang dan huruf pertama dikapitalisasi. Jika kosong, diisi default `Pemasukan` atau `Pengeluaran`.

### 4. Tebakan Kategori Pengeluaran (`category`)
| Kategori | Kata Kunci Regex |
| --- | --- |
| `Makan & Minum` | `makan`, `warteg`, `soto`, `nasi`, `mie`, `bakso`, `burger`, `kopi`, `teh`, `minum`, `cafe`, `resto`, `jajan`, `ayam` |
| `Transportasi` | `bensin`, `pertamax`, `pertalite`, `ojek`, `gojek`, `grab`, `maxim`, `parkir`, `tol`, `angkot`, `taksi`, `kereta`, `krl`, `bus` |
| `Belanja` | `belanja`, `supermarket`, `minimarket`, `indomaret`, `alfamart`, `pasar`, `baju`, `sepatu`, `toko` |
| `Tagihan` | `listrik`, `pln`, `token`, `air`, `pdam`, `pulsa`, `kuota`, `wifi`, `indihome`, `internet`, `bpjs`, `tagihan`, `kost` |
| `Hiburan` | `nonton`, `bioskop`, `game`, `steam`, `netflix`, `spotify`, `liburan`, `karaoke`, `jalan-jalan`, `wisata` |
| `Lainnya` | Fallback jika tidak ada kata kunci di atas yang cocok |

### Contoh Hasil Parsing
| Ucapan | Jenis | Kategori | Keterangan | Nominal |
| --- | --- | --- | --- | ---: |
| `"Makan siang soto 25 ribu"` | Pengeluaran | `Makan & Minum` | `Makan siang soto` | `Rp25.000` |
| `"Beli bensin pertamax 50rb"` | Pengeluaran | `Transportasi` | `Bensin pertamax` | `Rp50.000` |
| `"Bayar listrik pln 350.000"` | Pengeluaran | `Tagihan` | `Listrik pln` | `Rp350.000` |
| `"Terima gaji 8,5 juta"` | Pemasukan | `Pemasukan` | `Terima gaji` | `Rp8.500.000` |
| `"Kopi susu"` | Pengeluaran | `Makan & Minum` | `Kopi susu` | *(buka modal)* |

---

## Alur Foto Struk & OCR Modular

1. **Kompresi Client-Side** (*HTML5 Canvas*):
   - Jika lebar atau tinggi gambar melebihi `1200px`, ukuran diperkecil secara proporsional dengan sisi terpanjang `1200px`.
   - Dikonversi menjadi blob `image/jpeg` dengan kualitas `0.7` dan dikirim sebagai `receipt.jpg`.
2. **Penyimpanan & Pemrosesan Server**:
   - Endpoint `POST /transactions/scan-receipt` menyimpan file ke disk `public` pada path `receipts/{user_id}/...`.
   - Memanggil implementasi [`ReceiptReader`](app/Services/ReceiptReader.php) yang di-bind di [`AppServiceProvider`](app/Providers/AppServiceProvider.php) berdasarkan `RECEIPT_READER`.
3. **Dua Driver yang Tersedia**:
   - [`NullReceiptReader`](app/Services/NullReceiptReader.php) (`RECEIPT_READER=null`, bawaan): mengembalikan `{ total: null, merchant: null, date: null }` sehingga pengguna mengisi data manual.
   - [`AiReceiptReader`](app/Services/AiReceiptReader.php) (`RECEIPT_READER=ai`): membaca gambar dalam Base64 dan mengirim request (timeout 25 detik) ke **Google Gemini API (`gemini-1.5-flash`)** dengan `response_mime_type: application/json` untuk mengekstrak `total`, `merchant`, dan `date`.
4. **Pengisian Otomatis Modal Konfirmasi**:
   - Jika `total` terbaca → mengisi input nominal.
   - Jika `merchant` terbaca → mengisi keterangan `Belanja di {merchant}` dan kategori `Belanja`.
   - Jika `date` terbaca → mengisi tanggal & waktu `{date}T12:00`.
   - Pengguna selalu diberi kesempatan meninjau/mengubah data sebelum menyimpan.

**Contoh JSON Response dari `POST /transactions/scan-receipt`:**
```json
{
  "success": true,
  "receipt_path": "receipts/1/abc123.jpg",
  "receipt_url": "http://127.0.0.1:8000/storage/receipts/1/abc123.jpg",
  "data": {
    "total": 45000,
    "merchant": "Alfamart",
    "date": "2026-10-11"
  }
}
```

---

## Tech Stack

| Lapisan | Teknologi | Keterangan |
| --- | --- | --- |
| Backend | **PHP `^8.3`**, **Laravel `^13.17`** | Termasuk Laravel Tinker `^3.0` |
| Autentikasi | **Laravel Breeze `^2.4`** | Blade stack + verifikasi & reset password |
| Frontend | **Blade**, **Alpine.js `^3.4`**, **Tailwind CSS `^3.1`** | Plus `@tailwindcss/forms`, font Plus Jakarta Sans |
| Build Tool | **Vite `^8.0`**, `laravel-vite-plugin ^3.1` | Bundling aset CSS/JS |
| Database | **SQLite** (bawaan) | Kompatibel dengan MySQL / PostgreSQL |
| Vision OCR | **Google Gemini API (`gemini-1.5-flash`)** | Opsional, server-side via Laravel HTTP Client |
| Voice Input | **Web Speech API** | Client-side di browser (`id-ID`) |
| Testing & Lint | **PHPUnit `^12.5`**, **Mockery**, **Laravel Pint `^1.27`** | Termasuk Laravel Pail & Collision |

---

## Struktur Proyek

```text
Dompet_digital/
├── app/
│   ├── Helpers/
│   │   └── CurrencyHelper.php               # Helper format Rupiah (Rp25.000)
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Auth/                        # Controller autentikasi Laravel Breeze
│   │   │   ├── BudgetController.php         # update() batas anggaran per kategori
│   │   │   ├── DashboardController.php      # index() saldo, ringkasan, anggaran, filter
│   │   │   ├── ProfileController.php        # edit(), update(), destroy() akun
│   │   │   └── TransactionController.php    # CRUD, scanReceipt, setInitialBalance, exportCsv
│   │   └── Requests/
│   │       ├── StoreTransactionRequest.php  # Validasi transaksi baru (pesan ID)
│   │       └── UpdateTransactionRequest.php # Otorisasi & validasi update transaksi (pesan ID)
│   ├── Models/
│   │   ├── Budget.php                       # Relasi belongsTo User
│   │   ├── Transaction.php                  # Scope in(), out(), forMonth()
│   │   └── User.php                         # Relasi hasMany transactions() & budgets()
│   ├── Policies/
│   │   └── TransactionPolicy.php            # Isolasi data: view, update, delete
│   ├── Providers/
│   │   └── AppServiceProvider.php           # Binding ReceiptReader & directive @rupiah
│   └── Services/
│       ├── ReceiptReader.php                # Interface OCR struk
│       ├── NullReceiptReader.php            # Implementasi bawaan (input manual)
│       └── AiReceiptReader.php              # Implementasi Google Gemini 1.5 Flash
├── config/
│   └── app.php                              # Default timezone Asia/Jakarta
├── database/
│   ├── factories/                           # UserFactory, TransactionFactory, BudgetFactory
│   ├── migrations/
│   │   ├── 2026_10_11_000001_create_transactions_table.php
│   │   └── 2026_10_11_000002_create_budgets_table.php
│   └── seeders/
│       └── DatabaseSeeder.php               # Akun demo + 6 anggaran + 8 transaksi contoh
├── resources/views/
│   ├── auth/                                # Login & Register Bahasa Indonesia + views Breeze
│   ├── layouts/                             # app.blade.php (480px), guest.blade.php, navigation
│   ├── profile/                             # Kelola profil, password, hapus akun
│   └── dashboard.blade.php                  # UI utama + script suara, parser, kompresi Canvas
├── routes/
│   ├── web.php                              # Route dashboard, transaksi, anggaran, profil
│   └── auth.php                             # Route autentikasi Laravel Breeze
└── tests/
    ├── Feature/                             # 9 file feature test (Auth, Profile, Transaction)
    └── Unit/                                # 1 file unit test
```

---

## Skema Database (ERD)

```mermaid
erDiagram
    USERS ||--o{ TRANSACTIONS : "memiliki"
    USERS ||--o{ BUDGETS : "mengatur"

    USERS {
        bigint id PK
        string name
        string email UK
        timestamp email_verified_at
        string password
        string remember_token
        timestamp created_at
        timestamp updated_at
    }

    TRANSACTIONS {
        bigint id PK
        bigint user_id FK "cascadeOnDelete"
        enum type "in | out"
        string description
        bigint amount "unsignedBigInteger (Rp bulat)"
        string category
        string receipt_path "nullable"
        enum source "manual | voice | camera"
        datetime transacted_at
        timestamp created_at
        timestamp updated_at
    }

    BUDGETS {
        bigint id PK
        bigint user_id FK "cascadeOnDelete"
        string category
        bigint monthly_limit "unsignedBigInteger (Rp bulat)"
        timestamp created_at
        timestamp updated_at
    }
```

**Indeks penting:**
- `transactions`: indeks komposit `(user_id, transacted_at)` untuk mempercepat query ringkasan bulanan dan riwayat terbaru.
- `budgets`: indeks unik `(user_id, category)` sehingga setiap pengguna hanya memiliki satu batas anggaran per kategori.

---

## Daftar Endpoint & Kontrak API

Seluruh endpoint di bawah menggunakan middleware `['auth', 'verified']`:

| Method | URI | Nama Route | Respons | Keterangan |
| --- | --- | --- | --- | --- |
| `GET` | `/` | — | Redirect | Ke `/dashboard` jika login, atau `/login` jika tamu |
| `GET` | `/dashboard` | `dashboard` | HTML View | Query opsional: `?month=YYYY-MM&category=...` |
| `POST` | `/transactions` | `transactions.store` | Redirect / JSON `201` | Mengembalikan JSON jika header `Accept: application/json` |
| `GET` | `/transactions/{transaction}` | `transactions.show` | JSON `200` | Dilindungi `TransactionPolicy::view` |
| `PUT` | `/transactions/{transaction}` | `transactions.update` | Redirect / JSON `200` | Dilindungi `TransactionPolicy::update`; hapus foto lama jika diganti |
| `DELETE` | `/transactions/{transaction}` | `transactions.destroy` | Redirect / JSON `200` | Dilindungi `TransactionPolicy::delete`; hapus file struk di disk |
| `POST` | `/transactions/initial-balance` | `transactions.initial-balance` | Redirect | Membuat transaksi pemasukan `"Saldo Awal"` jika nominal `> 0` |
| `POST` | `/transactions/scan-receipt` | `transactions.scan-receipt` | JSON `200` | Upload gambar, simpan ke `public/receipts/{user_id}`, jalankan OCR |
| `GET` | `/transactions/export-csv` | `transactions.export-csv` | Stream CSV | UTF-8 BOM, mendukung query `?month=YYYY-MM&category=...` |
| `POST` | `/budgets` | `budgets.update` | Redirect | `updateOrCreate` limit anggaran bulanan berdasarkan kategori |
| `GET` / `PATCH` / `DELETE` | `/profile` | `profile.*` | HTML / Redirect | Lihat, perbarui, dan hapus akun pengguna |

Route autentikasi Breeze (`/login`, `/register`, `/forgot-password`, `/reset-password`, `/verify-email`, `/confirm-password`, `/password`, `/logout`) didefinisikan di [`routes/auth.php`](routes/auth.php).

---

## Aturan Validasi Input

| Endpoint / FormRequest | Field | Rules |
| --- | --- | --- |
| [`StoreTransactionRequest`](app/Http/Requests/StoreTransactionRequest.php) | `type` | `required`, `in:in,out` |
| | `description` | `required`, `string`, `max:255` |
| | `amount` | `required`, `integer`, `min:1` |
| | `category` | `required`, `string`, `max:100` |
| | `source` | `required`, `in:manual,voice,camera` |
| | `transacted_at` | `required`, `date` |
| | `receipt` | `nullable`, `image`, `mimes:jpeg,jpg,png,webp`, `max:4096` |
| | `receipt_path` | `nullable`, `string`, `max:255` |
| [`UpdateTransactionRequest`](app/Http/Requests/UpdateTransactionRequest.php) | Sama seperti di atas | Tanpa `source` dan `receipt_path` |
| `POST /transactions/scan-receipt` | `receipt` | `required`, `image`, `mimes:jpeg,jpg,png,webp`, `max:4096` |
| `POST /transactions/initial-balance` | `initial_balance` | `required`, `integer`, `min:0` |
| `POST /budgets` | `category` | `required`, `string`, `max:100` |
| | `monthly_limit` | `required`, `integer`, `min:0` |

Seluruh validasi transaksi, scan struk, saldo awal, dan anggaran dilengkapi pesan error dalam Bahasa Indonesia.

---

## Prasyarat Lingkungan

- **PHP**: `8.3+` (ekstensi aktif: `mbstring`, `openssl`, `pdo_sqlite`, `fileinfo`, `gd`, `curl`, `xml`, `zip`)
- **Composer**: `2.x`
- **Node.js**: `20+` & **NPM**: `10+`
- **Database**: SQLite (bawaan) atau MySQL / PostgreSQL

---

## Instalasi & Setup Lokal

### 1. Clone Repositori
```bash
git clone https://github.com/darmawanarif648-del/Dompet_digital.git
cd Dompet_digital
```

### 2. Opsi A — Setup Cepat (Script Composer)
```bash
composer setup
php artisan migrate --seed
php artisan storage:link
```

### 3. Opsi B — Setup Manual Langkah demi Langkah
```bash
composer install
cp .env.example .env
php artisan key:generate
```

Edit file `.env` sesuai tabel di bagian [Referensi Variabel Environment](#referensi-variabel-environment-env), lalu jalankan:
```bash
php artisan migrate --seed
php artisan storage:link
npm install
npm run build
```

### 4. Jalankan Aplikasi
```bash
php artisan serve
```
Atau jalankan script pengembangan bawaan Laravel 13:
```bash
composer dev
```
Buka peramban di `http://127.0.0.1:8000`.

---

## Referensi Variabel Environment (`.env`)

| Variabel | Default `.env.example` / Config | Rekomendasi | Keterangan |
| --- | --- | --- | --- |
| `APP_NAME` | `Laravel` | `"Dompet Arif"` | Nama aplikasi di `<title>` & email |
| `APP_LOCALE` | `en` | `id` | Locale aplikasi |
| `APP_TIMEZONE` | `Asia/Jakarta` *(di `config/app.php`)* | `Asia/Jakarta` | Zona waktu pencatatan & ringkasan bulan |
| `DB_CONNECTION` | `sqlite` | `sqlite` / `mysql` | Jika memakai MySQL, isi `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` |
| `RECEIPT_READER` | *(belum ada di `.env.example`)* | `null` atau `ai` | `null` = input manual, `ai` = OCR Gemini 1.5 Flash |
| `GEMINI_API_KEY` | *(belum ada di `.env.example`)* | *(API key Google AI Studio)* | Wajib jika `RECEIPT_READER=ai` (server-side only) |
| `VISION_API_KEY` | *(belum ada di `.env.example`)* | *(opsional)* | Nama variabel fallback jika `GEMINI_API_KEY` kosong |

---

## Akun Demo & Rincian Data Seeder

Perintah `php artisan migrate --seed` (atau `php artisan db:seed`) membuat satu akun demo beserta batas anggaran dan 8 transaksi contoh:

- **Email**: `arif@dompetarif.test`
- **Kata Sandi**: `password`

> **Perhatian:** `DatabaseSeeder` menghapus dan membuat ulang seluruh transaksi milik `arif@dompetarif.test` setiap kali dijalankan ulang.

### Batas Anggaran Default Seeder
| Kategori | Limit Bulanan |
| --- | ---: |
| `Makan & Minum` | `Rp2.000.000` |
| `Belanja` | `Rp1.200.000` |
| `Tagihan` | `Rp1.000.000` |
| `Transportasi` | `Rp750.000` |
| `Hiburan` | `Rp500.000` |
| `Lainnya` | `Rp500.000` |

### Ringkasan Transaksi Contoh Seeder
| Jenis | Keterangan | Kategori | Sumber | Nominal |
| --- | --- | --- | --- | ---: |
| Pemasukan | Saldo Awal Dompet | `Pemasukan` | `manual` | `Rp5.000.000` |
| Pemasukan | Gaji Bulanan | `Pemasukan` | `manual` | `Rp8.500.000` |
| Pengeluaran | Makan Siang Nasi Padang | `Makan & Minum` | `voice` | `Rp35.000` |
| Pengeluaran | Kopi Kenangan Senja | `Makan & Minum` | `manual` | `Rp24.000` |
| Pengeluaran | Bensin Pertamax Motor | `Transportasi` | `manual` | `Rp50.000` |
| Pengeluaran | Belanja Supermarket Bulanan | `Belanja` | `camera` | `Rp450.000` |
| Pengeluaran | Tagihan Listrik PLN | `Tagihan` | `manual` | `Rp380.000` |
| Pengeluaran | Nonton Bioskop IMAX | `Hiburan` | `voice` | `Rp110.000` |

**Total Pemasukan:** `Rp13.500.000` · **Total Pengeluaran:** `Rp1.049.000` · **Saldo Utama:** `Rp12.451.000`

---

## Uji Mikrofon & Kamera di HP (HTTPS)

*Web Speech API* dan akses kamera langsung dari browser ponsel hanya berjalan pada konteks aman (**HTTPS** atau `localhost`).

### Opsi 1: Cloudflare Tunnel
```bash
# Contoh instalasi di Windows: winget install Cloudflare.cloudflared
cloudflared tunnel --url http://localhost:8000
```
Buka URL `https://*.trycloudflare.com` yang dihasilkan di Google Chrome pada HP Anda.

### Opsi 2: Ngrok
```bash
php artisan serve --port=8000
ngrok http 8000
```
Buka URL HTTPS dari Ngrok pada HP, lalu izinkan akses mikrofon dan kamera saat diminta.

---

## Pengujian Otomatis & Standar Kode

Rangkaian pengujian di folder [`tests/`](tests) berisi **38 test case otomatis** dalam **10 file pengujian** (9 Feature + 1 Unit):

| File Pengujian | Jumlah Test | Cakupan |
| --- | :---: | --- |
| `tests/Feature/TransactionTest.php` | 13 | Dashboard & saldo, tambah manual, voice JSON, upload struk, scan receipt, update/delete sendiri, isolasi Policy `403`, kalkulasi saldo, saldo awal, ekspor CSV, set anggaran |
| `tests/Feature/ProfileTest.php` | 5 | Halaman profil, update data, reset status verifikasi email, hapus akun |
| `tests/Feature/Auth/AuthenticationTest.php` | 4 | Login, gagal login, logout |
| `tests/Feature/Auth/PasswordResetTest.php` | 4 | Lupa & reset password |
| `tests/Feature/Auth/EmailVerificationTest.php` | 3 | Halaman & proses verifikasi email |
| `tests/Feature/Auth/PasswordConfirmationTest.php` | 3 | Konfirmasi password |
| `tests/Feature/Auth/PasswordUpdateTest.php` | 2 | Ubah password |
| `tests/Feature/Auth/RegistrationTest.php` | 2 | Registrasi akun baru |
| `tests/Feature/ExampleTest.php` | 1 | Redirect `/` ke `/login` untuk tamu |
| `tests/Unit/ExampleTest.php` | 1 | Pengujian unit dasar |

Jalankan pengujian:
```bash
php artisan test
# atau bersihkan config cache terlebih dahulu
composer test
```

Rapikan format kode PHP menggunakan Laravel Pint:
```bash
vendor/bin/pint
```

---

## Deployment Produksi

```bash
composer install --no-dev --optimize-autoloader
npm install && npm run build
php artisan migrate --force
php artisan storage:link
php artisan route:cache
php artisan view:cache
```

> **Peringatan (`config:cache`):** Saat ini [`AppServiceProvider`](app/Providers/AppServiceProvider.php) dan [`AiReceiptReader`](app/Services/AiReceiptReader.php) masih membaca `RECEIPT_READER`, `GEMINI_API_KEY`, dan `VISION_API_KEY` langsung dengan `env()`. Jika `php artisan config:cache` dijalankan, pemanggilan `env()` di luar `config/*.php` akan mengembalikan `null` sehingga OCR AI akan nonaktif otomatis. Pindahkan variabel tersebut ke `config/services.php` terlebih dahulu sebelum mengaktifkan `config:cache`, atau lewati perintah tersebut.

---

## Troubleshooting & FAQ

| Masalah | Penyebab & Solusi |
| --- | --- |
| Error `vendor/autoload.php: No such file or directory` | Dependensi PHP belum terpasang. Jalankan `composer install` terlebih dahulu. |
| Foto struk tidak tampil (`404`) | Symlink storage belum dibuat. Jalankan `php artisan storage:link`. |
| Tombol **Suara** tidak berjalan / tidak didukung | Gunakan Google Chrome / Edge di `localhost` atau HTTPS (via Cloudflare Tunnel / Ngrok) dan pastikan izin mikrofon diberikan. |
| OCR struk selalu mengembalikan nilai kosong | Pastikan `RECEIPT_READER=ai` dan `GEMINI_API_KEY` valid di `.env`, serta **tidak** menjalankan `php artisan config:cache` selama variabel masih dibaca via `env()` langsung. Cek juga `storage/logs/laravel.log` untuk pesan dari `AiReceiptReader`. |
| Perubahan tampilan Tailwind/JS tidak muncul | Jalankan `npm run build` (produksi) atau `npm run dev` (pengembangan). |

---

## Status Fitur & Roadmap

### Sudah Tersedia
- [x] Autentikasi & manajemen profil lengkap berbasis Laravel Breeze (login & register Bahasa Indonesia)
- [x] Dashboard *mobile-first* (`max-w-[480px]`) dengan kartu saldo, ringkasan bulanan, toast notification, dan tema gelap otomatis
- [x] Pencatatan manual, suara (*Web Speech API* + parser Bahasa Indonesia), dan foto struk (kompresi Canvas `1200px`, JPEG `0.7`)
- [x] Layanan `ReceiptReader` modular (`NullReceiptReader` bawaan & `AiReceiptReader` Google Gemini 1.5 Flash)
- [x] Modal saldo awal otomatis untuk pengguna baru
- [x] Pemantauan anggaran bulanan per kategori dengan peringatan pemakaian `≥ 80%`
- [x] Filter bulan & kategori, paginasi riwayat (10/halaman), pratinjau struk *lightbox*, dan ekspor CSV (UTF-8 BOM)
- [x] Otorisasi ketat via `TransactionPolicy` & 38 test case PHPUnit di 10 file pengujian

### Rencana Pengembangan
- [ ] Tambahkan tangkapan layar asli aplikasi pada `docs/screenshots/` dan aktifkan tabel **Tampilan Aplikasi**
- [ ] Pindahkan `RECEIPT_READER`, `GEMINI_API_KEY`, dan `VISION_API_KEY` ke `config/services.php` agar aman saat `config:cache`
- [ ] Terjemahan Bahasa Indonesia penuh & styling konsisten pada halaman `/profile`, reset password, dan verifikasi email
- [ ] **PWA (Progressive Web App)**: tambah `manifest.json` & *service worker* agar bisa dipasang (*Add to Home Screen*)
- [ ] **Kategori Kustom**: pengguna dapat menambah/mengubah kategori di luar 6 kategori standar
- [ ] **Grafik Interaktif**: tren pengeluaran harian/mingguan dengan Chart.js atau ApexCharts
- [ ] **Notifikasi Telegram / WhatsApp**: pengingat otomatis saat batas anggaran mendekati atau terlampaui

---

## Lisensi

Proyek ini dirilis di bawah lisensi [MIT](https://opensource.org/licenses/MIT).

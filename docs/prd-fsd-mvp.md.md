**REAL PRD & FSD MVP (LARAVEL MONOLITH)**  
**Website Company Profile, Portal Sejarah & Buku Tamu Situs Rumah Pengasingan Bung Karno**

**Kelompok:** Situs Bung Karno  
**Anggota dan Role:**  
1\. Bebbi Aulia Maharani (Project Manager & Backend Developer)  
2\. Bani Wahdiani (System Analyst & Interviewer)  
3\. Zalfa Khairunnisa Chalik (Quality Assurance (QA) & Notulis)  
4\. Muhammad Auril Firmansyah (Frontend Developer & Network Analyst)

**Pemangku Kepentingan:** Pak Safrudin (Pengelola Situs) & Pak Mansur Hasyim (Guru Pembimbing)  
**Arsitektur Teknis:** Laravel Monolith (Blade Template \+ MySQL \+ Laravel Sanctum REST API)

# **1\. PRODUCT REQUIREMENTS DOCUMENT (REAL PRD)**

## **A. Latar Belakang & Masalah Aktual**

**Latar Belakang:** Situs Rumah Pengasingan Bung Karno di Ende, Nusa Tenggara Timur (1934–1938) merupakan cagar budaya nasional bernilai sejarah tinggi tempat dirumuskannya butir-butir Pancasila.

**Masalah Aktual:**

1\. Informasi profil situs, jam operasional, tata tertib cagar budaya, dan katalog benda peninggalan belum terpublikasi dalam satu portal digital resmi yang mudah diakses wisatawan sebelum berkunjung.  
2\. Pencatatan buku tamu pengunjung dan rekapitulasi jumlah kunjungan harian/bulanan masih dilakukan secara manual, sehingga pengelola kesulitan menyusun laporan statistik kunjungan secara cepat.  
3\. Belum tersedia antarmuka data (API) terstandar jika sewaktu-waktu data koleksi atau statistik kunjungan dibutuhkan oleh sistem informasi pariwisata daerah/pusat.

## **B. Tujuan Produk (MVP)**

Membangun aplikasi web berbasis Laravel Monolith yang berfungsi sebagai pusat informasi publik (Profil Sejarah, Info Kunjungan, Galeri Koleksi, Portal Artikel), sistem operasional Buku Tamu & Dashboard Rekap Pengunjung (dengan ekspor CSV), manajemen konten multi-role (Admin & Staff), serta penyedia REST API berbasis Laravel Sanctum.

## **C. Daftar Fitur MVP (Non-Kasir)**

| No | Kode | Fitur MVP | Deskripsi Kebutuhan | Target Pengguna |
| :---- | :---- | :---- | :---- | :---- |
| 1 | FEAT-01 | Autentikasi & Multi-Role (Admin & Staff) | Sistem login terenkripsi dengan pembagian hak akses: Admin (akses penuh termasuk kelola akun staff & profil situs) dan Staff (kelola artikel, galeri, serta input/rekap buku tamu). | Admin & Staff |
| 2 | FEAT-02 | Portal Publik (Profil, Galeri & Artikel) | Halaman terbuka tanpa login untuk membaca sejarah (1934–1938), info kunjungan/tata tertib, galeri koleksi peninggalan, serta pencarian artikel sejarah. | Pengunjung (Publik) |
| 3 | FEAT-03 | Manajemen Master Data Berelasi (CRUD) | Pengelolaan 3 master data utama yang saling berelasi (Kategori, Artikel Sejarah, Galeri Koleksi) dilengkapi Form Request validasi, pencarian, dan unggah foto (maks. 2 MB). | Admin & Staff |
| 4 | FEAT-04 | Buku Tamu Digital & Dashboard Rekap Kunjungan | Formulir pencatatan kunjungan tamu (oleh pengunjung di lokasi / diinput petugas) serta Dashboard Rekap statistik kunjungan (grafik harian/bulanan, filter tanggal, dan tombol Unduh CSV). | Pengunjung, Staff & Admin |
| 5 | FEAT-05 | Layanan REST API (Laravel Sanctum) | Menyediakan endpoint REST API berformat JSON yang diamankan dengan token Laravel Sanctum untuk integrasi data koleksi/artikel dan rekap kunjungan. | Sistem Eksternal / Developer |

## **D. Batasan Sistem (Di Luar Cakupan / Out of Scope)**

**Tanpa Modul Kasir / Tiket Masuk (POS):** Tidak memproses transaksi pembayaran tiket atau penjualan suvenir karena pengelolaan tiket diatur terpusat oleh pemerintah.  
**Tanpa Modul Absensi / Presensi Pegawai:** Tidak mengelola jadwal shift maupun rekap kehadiran pegawai situs.  
**Izin Deployment Domain Resmi:** Publikasi ke domain resmi aset negara menunggu persetujuan tertulis dari pemerintah pusat (tahap pengembangan menggunakan environment Staging).

# **2\. FUNCTIONAL SPECIFICATION DOCUMENT (FSD PER MODUL)**

## **A. Rincian Spesifikasi Modul Fungsional**

| Kode & Nama Fitur | Aktor / Role | Input & Validasi (Form Request) | Alur Proses (Step-by-step) | Kriteria Selesai (DoD) |
| :---- | :---- | :---- | :---- | :---- |
| **FEAT-01:** Autentikasi & Otorisasi Multi-Role | Admin & Staff | • email (required, email) • password (required, min:8) • Validasi Role via RoleMiddleware ('admin' vs 'staff') | 1\. Pengguna membuka /login dan submit form. 2\. Auth::attempt() verifikasi kredensial & regenerasi sesi. 3\. Redirect sesuai role: Admin ke dashboard penuh, Staff ke dashboard terbatas. 4\. Tombol Logout (POST /logout) menghapus sesi. | • Admin & Staff berhasil login. • Staff akses URL Admin return 403 Forbidden. • Tamu tanpa login akses /admin/\* redirect ke /login. |
| **FEAT-02:** Portal Informasi Publik (Profil, Galeri, Artikel) | Pengunjung Publik (Tanpa login) | • search (nullable, string, max:100) • category\_id (nullable, integer, exists:categories,id) | 1\. Akses beranda (/) untuk ringkasan profil, jam operasional, peta. 2\. Akses /profil-sejarah untuk narasi pengasingan & aturan cagar budaya. 3\. Akses /galeri dan /artikel untuk eksplorasi benda dan konten sejarah. | • Responsif pada desktop dan smartphone. • Pencarian & filter kategori berjalan akurat. • Slug artikel tidak valid return 404 Not Found. |
| **FEAT-03:** Manajemen Master Data Berelasi (CRUD) | Admin & Staff | • Kategori: name (req, max:100, unique) • Artikel: title (req, max:200), category\_id (req), content (req), thumbnail (opt, image\|max:2048), published\_at (req) • Galeri: title (req, max:150), category\_id (req), image\_path (req, image\|max:2048), description (req) | 1\. Admin/Staff pilih menu Kategori, Artikel, atau Galeri. 2\. Create: Isi form, upload berkas, simpan ke storage & MySQL. 3\. Read: Tabel relasi dengan pagination & search. 4\. Update & Delete: Ubah data, hapus file lama via modal. | • 3 master data CRUD berfungsi penuh dengan foreign key relasi. • Upload berkas \> 2 MB ditolak Form Request dengan pesan error yang jelas. |
| **FEAT-04:** Modul Buku Tamu Digital & Rekap Kunjungan | Pengunjung, Staff & Admin | • visitor\_name (req, max:100) • origin\_city (req, max:100) • visitor\_category (req, enum:Umum, Pelajar/Mahasiswa, Peneliti, Wisman) • visitor\_count (req, integer, min:1, max:500) • visit\_date (req, date) • notes (opt, max:255) | 1\. Input: Tamu mandiri (/buku-tamu) atau diinput petugas via panel admin. 2\. Validasi GuestBookRequest & simpan ke tabel guest\_books. 3\. Dashboard: Rekap statistik total harian/bulanan & grafik kunjungan. 4\. Ekspor CSV: Unduh berkas rekap sesuai rentang tanggal. | • Data tersimpan langsung menambah statistik dashboard rekap. • Filter rentang tanggal menyaring tabel dan file .csv secara akurat. |
| **FEAT-05:** Layanan REST API (Laravel Sanctum) | Aplikasi Eksternal / Developer | • Header: Authorization Bearer \<token\>, Accept: application/json • Query: date (opt, YYYY-MM-DD) | 1\. Admin generate Personal Access Token Sanctum. 2\. Client request GET ke /api/v1/koleksi atau /api/v1/rekap-kunjungan. 3\. Middleware auth:sanctum verifikasi token. 4\. Return JSON respons (200 OK jika valid, 401 jika unauthorized). | • Minimal 2 endpoint REST API aktif dan teruji. • Status 200 OK saat token valid, 401 Unauthorized jika tanpa token. |

## **B. Rancangan Basis Data (MySQL ERD & Relasi Tabel)**

**1\. Tabel users (Multi-Role)**

| Nama Kolom | Tipe Data | Keterangan / Constraint |
| :---- | :---- | :---- |
| id | BIGINT UNSIGNED | Primary Key, Auto Increment |
| name | VARCHAR(100) | Nama pengelola / staff |
| email | VARCHAR(150) | Unique, kredensial login |
| password | VARCHAR(255) | Enkripsi Bcrypt |
| role | ENUM('admin', 'staff') | Default: 'staff' |
| created\_at, updated\_at | TIMESTAMP | Waktu pembuatan & update akun |

**2\. Tabel categories (Master Kategori Konten)**

| Nama Kolom | Tipe Data | Keterangan / Constraint |
| :---- | :---- | :---- |
| id | BIGINT UNSIGNED | Primary Key, Auto Increment |
| name | VARCHAR(100) | Unique, nama kategori |
| slug | VARCHAR(120) | Unique, URL slug |
| created\_at, updated\_at | TIMESTAMP | Waktu pembuatan & update kategori |

**3\. Tabel site\_profiles (Master Profil & Info Kunjungan)**

| Nama Kolom | Tipe Data | Keterangan / Constraint |
| :---- | :---- | :---- |
| id | BIGINT UNSIGNED | Primary Key, Auto Increment |
| title | VARCHAR(150) | Judul profil situs |
| history\_narrative | LONGTEXT | Narasi sejarah pengasingan |
| opening\_hours | VARCHAR(100) | Jadwal operasional kunjungan |
| visitor\_rules | TEXT | Tata tertib pengunjung cagar budaya |
| address | TEXT | Alamat lengkap & peta lokasi |
| updated\_by | BIGINT UNSIGNED | Foreign Key ke users.id (Admin) |
| updated\_at | TIMESTAMP | Waktu pembaruan profil |

**4\. Tabel articles (Master Artikel Sejarah — Berelasi ke categories & users)**

| Nama Kolom | Tipe Data | Keterangan / Constraint |
| :---- | :---- | :---- |
| id | BIGINT UNSIGNED | Primary Key, Auto Increment |
| category\_id | BIGINT UNSIGNED | Foreign Key ke categories.id |
| user\_id | BIGINT UNSIGNED | Foreign Key ke users.id (Penulis) |
| title | VARCHAR(200) | Judul artikel sejarah |
| slug | VARCHAR(220) | Unique, URL ramah SEO |
| thumbnail | VARCHAR(255) | Nullable, path cover gambar |
| content | LONGTEXT | Konten lengkap artikel |
| published\_at | DATE | Tanggal publikasi |
| created\_at, updated\_at | TIMESTAMP | Waktu pembuatan & update artikel |

**5\. Tabel galleries (Master Galeri Koleksi — Berelasi ke categories & users)**

| Nama Kolom | Tipe Data | Keterangan / Constraint |
| :---- | :---- | :---- |
| id | BIGINT UNSIGNED | Primary Key, Auto Increment |
| category\_id | BIGINT UNSIGNED | Foreign Key ke categories.id |
| user\_id | BIGINT UNSIGNED | Foreign Key ke users.id (Pengunggah) |
| title | VARCHAR(150) | Nama benda / koleksi peninggalan |
| image\_path | VARCHAR(255) | Path gambar koleksi di storage |
| description | TEXT | Deskripsi & sejarah benda |
| year\_era | VARCHAR(50) | Nullable, estimasi era (contoh: 1935\) |
| created\_at, updated\_at | TIMESTAMP | Waktu diunggah & diperbarui |

**6\. Tabel guest\_books (Transaksi / Operasional Buku Tamu)**

| Nama Kolom | Tipe Data | Keterangan / Constraint |
| :---- | :---- | :---- |
| id | BIGINT UNSIGNED | Primary Key, Auto Increment |
| recorded\_by | BIGINT UNSIGNED | Nullable, FK ke users.id (null jika input mandiri) |
| visitor\_name | VARCHAR(100) | Nama lengkap pengunjung / ketua rombongan |
| origin\_city | VARCHAR(100) | Kota asal atau instansi |
| visitor\_category | ENUM('Umum', 'Pelajar/Mahasiswa', 'Peneliti', 'Wisman') | Kategori pengunjung |
| visitor\_count | INT UNSIGNED | Default: 1, jumlah rombongan |
| visit\_date | DATE | Tanggal kunjungan |
| notes | VARCHAR(255) | Nullable, kesan & pesan |
| created\_at, updated\_at | TIMESTAMP | Waktu pencatatan buku tamu |

## **C. Daftar Rute Sistem (Web & REST API Sanctum)**

| Method | Endpoint URL | Controller & Method | Middleware | Deskripsi Fungsional |
| :---- | :---- | :---- | :---- | :---- |
| GET | / | PublicController@index | web | Beranda publik (profil ringkas, jam operasional, peta). |
| GET | /profil-sejarah | PublicController@profile | web | Profil sejarah lengkap (1934–1938) & tata tertib. |
| GET | /galeri | PublicController@galleries | web | Galeri foto koleksi benda bersejarah per kategori. |
| GET | /artikel | PublicController@articles | web | Portal daftar & pencarian artikel sejarah. |
| GET | /artikel/{slug} | PublicController@showArticle | web | Halaman baca detail artikel sejarah. |
| GET/POST | /buku-tamu | PublicGuestBookController@create/store | web | Formulir mandiri pencatatan kunjungan tamu. |
| GET/POST | /login | AuthController@showLogin / login | guest | Form & autentikasi login multi-role. |
| POST | /logout | AuthController@logout | auth | Terminasi sesi pengguna dan redirect ke /. |
| GET | /admin/dashboard | DashboardController@index | auth | Dashboard ringkasan statistik & menu sesuai role. |
| RESOURCE | /admin/categories | CategoryController | auth | CRUD master kategori konten (Admin & Staff). |
| RESOURCE | /admin/articles | ArticleController | auth | CRUD artikel sejarah & upload cover (Admin & Staff). |
| RESOURCE | /admin/galleries | GalleryController | auth | CRUD koleksi foto galeri peninggalan (Admin & Staff). |
| RESOURCE | /admin/guest-books | GuestBookController | auth | Input & kelola catatan buku tamu (Admin & Staff). |
| GET | /admin/rekap-kunjungan | ReportController@index | auth | Dashboard grafik statistik kunjungan & filter tanggal. |
| GET | /admin/rekap-kunjungan/export | ReportController@exportCsv | auth | Unduh laporan rekapitulasi pengunjung format .csv. |
| GET/PUT | /admin/profil | SiteProfileController@edit/update | auth, role:admin | Kelola data profil & tata tertib (Khusus Admin). |
| RESOURCE | /admin/users | UserController | auth, role:admin | Kelola akun dan otorisasi staff (Khusus Admin). |
| POST | /api/v1/login | Api\\AuthController@issueToken | api | Generate Personal Access Token (Laravel Sanctum). |
| GET | /api/v1/koleksi | Api\\GalleryApiController@index | auth:sanctum | Endpoint JSON koleksi galeri benda bersejarah. |
| GET | /api/v1/rekap-kunjungan | Api\\ReportApiController@summary | auth:sanctum | Endpoint JSON rekap statistik kunjungan wisatawan. |

## **D. Standar Keamanan, QA & Deployment Staging**

**Keamanan Sistem:** Proteksi CSRF (@csrf) pada seluruh form web, proteksi XSS melalui Blade escaping ({{ }}), hashing password Bcrypt, pembatasan role menggunakan middleware, serta validasi berkas gambar maksimal 2 MB (jpg, jpeg, png, webp).  
**Quality Assurance (QA):** Pengujian fungsional mencakup seluruh skenario positif dan negatif (TC-01 s.d. TC-10) meliputi login multi-role, CRUD relasi, validasi upload file \> 2 MB, input & ekspor CSV buku tamu, serta uji respons REST API Sanctum (200 & 401).  
**Deployment Staging:** Aplikasi di-deploy ke server staging lengkap dengan dokumentasi PRD & FSD pada folder docs/ repository GitHub dan halaman Spesifikasi Proyek.
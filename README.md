# 🏫 SDN Nusantara Jaya - Website Sekolah

Website sekolah dasar lengkap dengan PHP Native + MySQL dan Admin Panel CRUD.

---

## 📁 Struktur File

```
sekolah/
├── index.php                  ← Halaman beranda (homepage)
├── tentang.php                ← Halaman tentang kami
├── program.php                ← Halaman program unggulan
├── galeri.php                 ← Halaman galeri
├── kontak.php                 ← Halaman kontak
├── database.sql               ← Script database
│
├── includes/
│   ├── config.php             ← Konfigurasi database & helper
│   ├── header.php             ← Header & navbar (include)
│   └── footer.php             ← Footer (include)
│
├── css/
│   ├── style.css              ← CSS website publik
│   └── admin.css              ← CSS panel admin
│
├── js/
│   └── main.js                ← JavaScript website
│
├── img/                       ← Folder upload gambar
│
└── admin/
    ├── login.php              ← Halaman login admin
    ├── logout.php             ← Logout
    ├── layout.php             ← Layout sidebar admin
    ├── dashboard.php          ← Dashboard
    ├── pengaturan.php         ← Edit info sekolah, logo, hero
    ├── kepala_sekolah.php     ← CRUD kepala sekolah
    ├── program.php            ← CRUD program unggulan
    ├── galeri.php             ← CRUD galeri foto
    ├── visi_misi.php          ← Edit visi & misi
    └── ganti_password.php     ← Ganti password admin
```

---

## 🚀 Cara Instalasi

### 1. Persyaratan
- PHP 7.4+ / PHP 8.x
- MySQL 5.7+ / MariaDB
- Web server: Apache / XAMPP / Laragon

### 2. Setup Database
```sql
-- Buka phpMyAdmin atau MySQL CLI
-- Import file: database.sql
```

Atau jalankan via terminal:
```bash
mysql -u root -p < database.sql
```

### 3. Konfigurasi
Edit file `includes/config.php`:
```php
define('DB_HOST', 'localhost');   // Host database
define('DB_USER', 'root');        // Username MySQL
define('DB_PASS', '');            // Password MySQL
define('DB_NAME', 'db_sekolah'); // Nama database

define('BASE_URL', 'http://localhost/sekolah/'); // Sesuaikan URL
```

### 4. Permissions Folder
```bash
chmod 755 img/
chmod 755 admin/
```

### 5. Akses Website
- **Website**: http://localhost/sekolah/
- **Admin Panel**: http://localhost/sekolah/admin/login.php

---

## 🔐 Login Admin Default
```
Username : admin
Password : admin123
```
> ⚠️ **PENTING**: Ganti password setelah pertama kali login!

---

## ✨ Fitur Website

### Halaman Publik (Multi-Page)
- ✅ **index.php** - Beranda dengan hero, stats, quick links
- ✅ **tentang.php** - Profil sekolah, visi misi, kepala sekolah
- ✅ **program.php** - Daftar program unggulan
- ✅ **galeri.php** - Galeri foto dengan filter kategori & lightbox
- ✅ **kontak.php** - Info kontak, peta, sosmed
- ✅ **Navbar** fixed dengan active state per halaman
- ✅ **Footer** lengkap dengan copyright
- ✅ **Animasi scroll** (slide alpha dari bawah)
- ✅ **Responsive** mobile-friendly
- ✅ **Back to top** button

### Admin Panel
- ✅ **Dashboard** statistik & aksi cepat
- ✅ **Pengaturan Umum**: nama, tagline, kontak, sosmed, upload logo & hero
- ✅ **Kepala Sekolah**: tambah/edit/hapus + upload foto
- ✅ **Program**: tambah/edit/hapus/toggle aktif
- ✅ **Galeri**: upload foto, edit, hapus, filter kategori, pagination
- ✅ **Visi & Misi**: editor dengan preview langsung
- ✅ **Ganti Password**: keamanan akun admin

---

## 🎨 Desain
- **Font**: Fredoka One (judul) + Nunito (body)
- **Warna**: Educational Blue (#1565C0) + Orange (#FF9800)
- **Animasi**: Scroll reveal, floating shapes, counter, bounce
- **Target**: Sekolah Dasar (SD) - professional & educational

---

## 🛠️ Kustomisasi
1. Ganti nama sekolah di `includes/config.php` → `SITE_NAME`
2. Update data di Admin Panel → Pengaturan Umum
3. Upload logo & foto hero di Admin Panel
4. Tambahkan program dan galeri melalui admin

---

## 📞 Kontak Developer
Dibuat dengan ❤️ untuk pendidikan Indonesia.

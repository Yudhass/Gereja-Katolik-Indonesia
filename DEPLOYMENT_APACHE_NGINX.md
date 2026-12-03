# Deployment Apache & Nginx — Info Gereja Katolik Indonesia

Dokumen ini berisi konfigurasi siap pakai untuk menjalankan aplikasi di Apache dan Nginx, serta perbaikan masalah CSS tidak termuat.

## 1. Ringkasan Arsitektur Aplikasi

- **Entry point**: `public/index.php`
- **Front controller (Apache)**: `public/.htaccess` me-rewrite request non-file/non-folder ke `index.php`
- **Front controller (root subfolder Apache)**: `.htaccess` di root proyek meneruskan request ke `public/`
- **Router dev bawaan**: `router.php` hanya untuk PHP built-in server (`php -S ... router.php`), bukan untuk produksi Apache/Nginx
- **Base URL**: diatur lewat `BASEURL`/`base_url()` dari `app/core/Config.php`; bisa auto-detect, tapi **produksi sebaiknya set eksplisit** di `.env`

## 2. Masalah CSS Tidak Termuat (infogereja.my.id)

### Gejala
- HTML memuat CSS dari `https://infogereja.my.id/assets/css/guest.css`
- Request aset tersebut mengembalikan **404** dari aplikasi
- File fisik ada di `public/assets/css/guest.css`
- Request `https://infogereja.my.id/public/assets/css/guest.css` mengembalikan **200**

### Penyebab
Document root web server masih mengarah ke **root proyek**, bukan ke folder **`public/`**. Karena file aset berada di `public/assets/...`, URL `/assets/...` tidak ditemukan sebagai file statis di root proyek lalu jatuh ke front controller dan menjadi 404.

### Solusi
Arahkan DocumentRoot/root web server ke folder `public/`.

> Struktur aman produksi: hanya `public/` yang terekspos publik. Folder `app/`, `storage/`, `.env`, `_DEV/` tetap di luar document root publik.

## 3. Konfigurasi Apache

### 3.1 Persyaratan
- Apache 2.4+
- Modul `mod_rewrite` aktif
- PHP terpasang (mod_php atau PHP-FPM; contoh di bawah umum untuk Apache+PHP)

Aktifkan modul rewrite (Debian/Ubuntu):

```bash
sudo a2enmod rewrite
sudo systemctl restart apache2
```

### 3.2 Opsi A — Direkomendasikan (VirtualHost, DocumentRoot ke `public/`)

Gunakan ini untuk domain/root deployment seperti `https://infogereja.my.id/`.

**File contoh:** `/etc/apache2/sites-available/infogereja.conf`

```apache
<VirtualHost *:80>
    ServerName infogereja.my.id
    ServerAlias www.infogereja.my.id

    DocumentRoot /var/www/Gereja-Katolik-Indonesia/public

    <Directory /var/www/Gereja-Katolik-Indonesia/public>
        AllowOverride All
        Require all granted
        Options -Indexes +FollowSymLinks
    </Directory>

    # Proteksi tambahan jika konfigurasi berubah
    <DirectoryMatch "/(\.git|app|storage|_DEV|mvc|mvc copy|mvc.backup)">
        Require all denied
    </DirectoryMatch>

    <FilesMatch "^\.">
        Require all denied
    </FilesMatch>

    ErrorLog ${APACHE_LOG_DIR}/infogereja-error.log
    CustomLog ${APACHE_LOG_DIR}/infogereja-access.log combined
</VirtualHost>
```

Aktifkan site:

```bash
sudo a2ensite infogereja.conf
sudo apachectl configtest
sudo systemctl reload apache2
```

### 3.3 `.htaccess` yang Dipakai (sudah ada di repo)

**`public/.htaccess`** — front controller untuk aset/rute aplikasi:

```apache
Options -Indexes
<IfModule mod_rewrite.c>
    Options +FollowSymlinks
    RewriteEngine on
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^(.*)$ index.php [L,QSA]
</IfModule>
```

**`.htaccess` root** — hanya relevan jika deploy mode subfolder dan docroot bukan `public/`:

```apache
<IfModule mod_rewrite.c>
    RewriteEngine on
    RewriteRule ^$ public/ [L]
    RewriteRule (.*) public/$1 [L]
</IfModule>
```

### 3.4 Opsi B — Subfolder (tidak direkomendasikan untuk produksi)

Contoh URL: `http://localhost/Gereja-Katolik-Indonesia/`

- Pastikan `AllowOverride All` aktif untuk direktori proyek.
- Root `.htaccess` proyek akan meneruskan request ke `public/`.
- Set `.env`:

```env
FOLDER_PROJECT=Gereja-Katolik-Indonesia
BASE_URL=http://localhost/Gereja-Katolik-Indonesia/
```

Catatan: mode ini kurang aman karena root proyek berada di bawah document root. Jika tetap dipakai, pastikan `.env`, `app/`, `storage/`, `_DEV/` tidak dapat diakses publik.

Tambahan proteksi di `.htaccess` root (opsional tapi disarankan):

```apache
<FilesMatch "^\.env">
    Require all denied
</FilesMatch>

<IfModule mod_rewrite.c>
    RewriteEngine on
    RewriteRule ^$ public/ [L]
    RewriteRule (.*) public/$1 [L]
</IfModule>
```

## 4. Konfigurasi Nginx

Nginx **tidak membaca `.htaccess`**. Aturan rewrite harus ditulis di server block.

### 4.1 Persyaratan
- Nginx
- PHP-FPM (versi sesuai server, mis. 8.1/8.2/8.3)

### 4.2 Server Block (root domain, direkomendasikan)

**File contoh:** `/etc/nginx/sites-available/infogereja`

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name infogereja.my.id www.infogereja.my.id;

    root /var/www/Gereja-Katolik-Indonesia/public;
    index index.php index.html;

    charset utf-8;
    client_max_body_size 10m; # sesuaikan dengan MAX_UPLOAD_SIZE

    # Blok file/folder tersembunyi (.env, .git, dll)
    location ~ /\.(?!well-known).* {
        deny all;
    }

    # Front controller aplikasi
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # PHP-FPM
    location ~ \.php$ {
        try_files $uri =404;
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.2-fpm.sock; # SESUAIKAN versi/socket PHP
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT $realpath_root;
        fastcgi_index index.php;
        fastcgi_hide_header X-Powered-By;
    }

    # Aset statis
    location ~* \.(?:css|js|mjs|jpg|jpeg|png|gif|webp|svg|ico|woff|woff2|ttf|eot|otf)$ {
        expires 7d;
        access_log off;
        add_header Cache-Control "public, max-age=604800";
        try_files $uri =404;
    }

    access_log /var/log/nginx/infogereja.access.log;
    error_log  /var/log/nginx/infogereja.error.log;
}
```

Aktifkan dan reload:

```bash
sudo ln -s /etc/nginx/sites-available/infogereja /etc/nginx/sites-enabled/infogereja
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl status php8.2-fpm
```

> Sesuaikan `fastcgi_pass` dengan socket PHP-FPM server kamu. Contoh umum:
> - `/run/php/php8.2-fpm.sock`
> - `/run/php/php8.1-fpm.sock`
> - `127.0.0.1:9000`

### 4.3 Catatan Nginx untuk Subfolder

Jika harus di subfolder (mis. `/gereja/`), butuh konfigurasi `location /gereja/` + `alias/root` yang hati-hati dan penyesuaian `BASE_URL`. Untuk aplikasi ini, **lebih sederhana dan aman** menggunakan subdomain/domain dengan docroot `public/`.

## 5. Konfigurasi `.env` Produksi

Salin `.env.example` menjadi `.env`, lalu sesuaikan:

```env
APP_ENV=production
APP_DEBUG=false

DB_HOST=localhost
DB_USER=...
DB_PASS=...
DB_NAME=db_gereja
DB_PORT=3306

# WAJIB set eksplisit di produksi
BASE_URL=https://infogereja.my.id/

# Jika docroot sudah ke public/, biarkan kosong atau tidak dipakai sebagai prefix URL
FOLDER_PROJECT=
```

Penting:
- `BASE_URL` harus berakhiran `/`.
- Gunakan `https://` jika situs memakai SSL.
- `APP_DEBUG=false` di produksi untuk menghindari bocornya detail error.

## 6. Permission / Writable

Pastikan user web server (mis. `www-data`) bisa menulis ke lokasi yang dibutuhkan:

```bash
cd /var/www/Gereja-Katolik-Indonesia

# owner/group sesuai web server
sudo chown -R www-data:www-data storage public/img

# permission aman umum
sudo find storage public/img -type d -exec chmod 775 {} \;
sudo find storage public/img -type f -exec chmod 664 {} \;
```

Direktori yang perlu writable:
- `storage/logs/` — log aplikasi
- `public/img/` atau folder sesuai `UPLOAD_FOLDER` di `.env` — upload file

Pastikan `.env` tidak bisa diakses publik. Dengan docroot ke `public/`, ini sudah aman secara struktur.

## 7. Verifikasi Setelah Deploy

Jalankan cek berikut:

```bash
# Harus 200 OK (bukan 404)
curl -I https://infogereja.my.id/assets/css/guest.css
curl -I https://infogereja.my.id/assets/css/bootstrap.min.css

# Halaman utama harus 200
curl -I https://infogereja.my.id/

# Route aplikasi harus 200/redirect normal, bukan 404 web server
curl -I https://infogereja.my.id/cari
curl -I https://infogereja.my.id/jadwal
curl -I https://infogereja.my.id/login
```

Checklist:
- [ ] `BASE_URL` di `.env` sesuai domain produksi
- [ ] DocumentRoot/root menunjuk ke `.../public`
- [ ] `mod_rewrite` aktif (Apache) / `try_files` benar (Nginx)
- [ ] `storage/logs/` writable
- [ ] folder upload writable
- [ ] `APP_DEBUG=false`
- [ ] `.env` tidak terekspos publik

## 8. Troubleshooting Cepat

| Gejala | Penyebab umum | Solusi |
|---|---|---|
| CSS/JS 404, tapi file ada di `public/assets/...` | DocumentRoot salah (mengarah ke root proyek) | Arahkan docroot ke `public/` |
| Semua route selain `/` 404 | Rewrite tidak aktif | Apache: aktifkan `mod_rewrite` + `AllowOverride All`; Nginx: cek `try_files ... /index.php?$query_string` |
| 403 Forbidden | Permission/AllowOverride salah | Pastikan `Require all granted` dan permission folder benar |
| 500 Internal Server Error | Error PHP/config | Cek `storage/logs/`, error log Apache/Nginx, `APP_DEBUG` sementara di staging |
| Upload gagal | Folder upload tidak writable | `chown/chmod` folder `UPLOAD_FOLDER` |
| URL asset salah/ganda subfolder | `BASE_URL`/`FOLDER_PROJECT` tidak sesuai mode deploy | Set `BASE_URL` eksplisit; untuk root domain ke `public/`, kosongkan `FOLDER_PROJECT` |
| `.env` tidak terbaca | File tidak ada / permission | Salin `.env.example` ke `.env`, pastikan readable oleh PHP |

## 9. Perubahan yang Dilakukan di Kode (CSS Cache-Busting)

Sesuai permintaan, query string versi CSS (`?v=...`) dihapus agar CSS di-load langsung:

- `app/views/layouts/guest_openTag.php` — `guest.css?v=...` → `guest.css`
- `app/views/layouts/openTag.php` — `admin.css?v=...` → `admin.css`
- `app/views/errors/404.php` — `guest.css?v=...` → `guest.css`
- `app/views/errors/403.php` — `guest.css?v=...` → `guest.css`
- `app/views/auth/login_admin.php` — `guest.css?v=...` → `guest.css`
- `app/views/auth/register_admin.php` — `guest.css?v=...` → `guest.css`

Catatan: jika ke depan ingin cache-busting lagi, gunakan strategi berbasis file hash/build (mis. rename file saat build) atau versi yang dikelola otomatis, agar tidak perlu edit manual query string.

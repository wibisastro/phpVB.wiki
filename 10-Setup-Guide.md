# Setup Guide

Panduan instalasi dan konfigurasi phpVB untuk development environment.

---

## Prasyarat

- PHP >= 8.4
- MySQL/MariaDB
- Apache dengan mod_rewrite
- Composer
- 7-Zip (Windows only)

---

## Windows (Laragon/XAMPP/WAMP)

### 1. Install Environment

Install Laragon (direkomendasikan) dengan PHP 8.4. Jika menggunakan Laragon versi lama, update PHP melalui Settings > PHP Version.

Pastikan Composer terinstall dan merujuk ke PHP 8.4:

```bash
php -v        # Pastikan output menunjukkan PHP 8.4.x
composer -V   # Pastikan Composer terinstall
```

### 2. Clone Repository

```bash
cd C:/laragon/www
git clone https://github.com/wibisastro/phpVB.git
```

Atau download ZIP dari branch master.

### 3. Install Dependencies

```bash
cd C:/laragon/www/phpVB
composer install
```

### 4. Konfigurasi MeekroDB

Tambahkan 3 baris berikut ke file `vendor/sergeytsalkov/meekrodb/db.class.php` di sekitar baris 92:

```php
# gov2 conf
public static $error_handler;
public static $throw_exception_on_error;
public static $throw_exception_on_nonsql_error;
```

### 5. Setup Database

Buat database di MySQL, lalu import schema:

```bash
mysql -u root -p < apps/home/sql/sql.sql
```

### 6. Konfigurasi DSN

Edit file `apps/home/xml/dsnSource.local.xml` dan sesuaikan credential:

```xml
<dsn>
  <name>master</name>
  <host>localhost</host>
  <user>root</user>
  <pass>password_anda</pass>
  <db>gov2core</db>
</dsn>
```

### 7. Setup Domain Lokal

Tambahkan entry di `C:\Windows\System32\drivers\etc\hosts`:

```
127.0.0.1 gov2core.local
```

Buat konfigurasi VirtualHost Apache:

```conf
<VirtualHost *:80>
    DocumentRoot "C:/laragon/www/phpVB/public"
    ServerName gov2core.local
    <Directory "C:/laragon/www/phpVB/public">
        AllowOverride All
        Require all granted
    </Directory>
    ErrorLog "C:/laragon/www/phpVB/logs/gov2core_error.log"
    CustomLog "C:/laragon/www/phpVB/logs/gov2core_access.log" combined
</VirtualHost>
```

> Di Laragon, VirtualHost biasanya otomatis dibuat. Cek di Menu > Apache > sites-enabled.

### 8. Jalankan

Restart Apache, lalu buka `http://gov2core.local` di browser.

---

## Linux Ubuntu (Apache)

### 1. Install PHP 8.4 & Dependencies

```bash
sudo apt update
sudo apt install -y apache2 mysql-server \
    php8.4 libapache2-mod-php8.4 \
    php8.4-{common,cli,fpm,mbstring,xml,zip,curl,gd,mysqli,opcache,intl,bcmath,simplexml} \
    unzip curl

# Install Composer
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
```

### 2. Aktifkan Services

```bash
sudo systemctl enable apache2 && sudo systemctl start apache2
sudo systemctl enable mysql && sudo systemctl start mysql
```

### 3. Verifikasi

```bash
php -v                          # Harus PHP 8.4.x
sudo systemctl status apache2   # Harus active
sudo systemctl status mysql     # Harus active
composer -V                     # Harus terinstall
```

Jika Composer tidak merujuk ke PHP 8.4:

```bash
# Tambahkan alias di ~/.bashrc
echo 'alias composer="php8.4 /usr/local/bin/composer"' >> ~/.bashrc
source ~/.bashrc

# Clear cache dan verifikasi
hash -r
composer clear-cache
composer -V
```

### 4. Pastikan Extensions PHP 8.4 Aktif

```bash
php8.4 -m  # Lihat daftar extension yang aktif
```

Jika ada extension yang kurang:

```bash
sudo apt install php8.4-{common,cli,fpm,mbstring,xml,zip,curl,gd,mysqli}
sudo phpenmod -v 8.4 -s ALL *
```

### 5. Clone Repository

```bash
cd /var/www
git clone https://github.com/anggunwibowo/phpVB.git
cd phpVB
composer install
```

### 6. Konfigurasi MeekroDB

Sama seperti di Windows -- tambahkan 3 baris ke `vendor/sergeytsalkov/meekrodb/db.class.php` baris 92:

```php
# gov2 conf
public static $error_handler;
public static $throw_exception_on_error;
public static $throw_exception_on_nonsql_error;
```

### 7. Setup Database

```bash
mysql -u root -p < apps/home/sql/sql.sql
```

Edit `apps/home/xml/dsnSource.local.xml` sesuai credential database.

### 8. Setup Domain Lokal

```bash
# Tambah host entry
sudo tee -a /etc/hosts <<EOF
127.0.0.1 gov2core.local
EOF

# Buat konfigurasi Apache
sudo tee /etc/apache2/sites-available/gov2core.local.conf <<EOF
<VirtualHost *:80>
    ServerName gov2core.local
    ServerAlias www.gov2core.local
    DocumentRoot /var/www/phpVB/public

    <Directory /var/www/phpVB/public>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog \${APACHE_LOG_DIR}/gov2core_error.log
    CustomLog \${APACHE_LOG_DIR}/gov2core_access.log combined
</VirtualHost>
EOF

# Aktifkan site dan module
sudo a2enmod rewrite proxy proxy_http
sudo a2ensite gov2core.local.conf
sudo systemctl restart apache2
```

### 9. Set Permissions

```bash
sudo chown -R www-data:www-data /var/www/phpVB
sudo chmod -R 755 /var/www/phpVB
```

### 10. Jalankan

Buka `http://gov2core.local` di browser.

---

## Verifikasi Instalasi

Setelah setup selesai, jalankan quality check:

```bash
# Jalankan semua test
composer test

# Static analysis
composer lint

# Code style check
composer cs-fix

# Lint + test sekaligus
composer check
```

---

## Environment Configuration

### File `.env` (v5.0.2+ Modern)

Sejak v5.0.2, phpVB mendukung konfigurasi via `.env` file menggunakan `vlucas/phpdotenv`. Buat file `.env` di root project:

```bash
# Database (opsional, alternatif dari XML DSN)
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=password_anda
DB_NAME=gov2core
DB_PORT=3306
DB_CHARSET=utf8mb4

# Application
APP_STAGE=local
APP_DEBUG=true

# Supabase (opsional)
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...
```

> **Note:** `.env` bersifat opsional. Konfigurasi XML DSN tetap didukung dan diprioritaskan jika keduanya ada.

### XML Config per-Environment (Legacy)

phpVB juga menggunakan XML config per-environment. File DSN tersedia dalam beberapa varian:

| File | Environment |
|------|-------------|
| `dsnSource.local.xml` | Development lokal |
| `dsnSource.dev.xml` | Server development |
| `dsnSource.siap.xml` | Production |

Environment aktif ditentukan oleh constant `STAGE` yang di-set saat bootstrap.

---

## Troubleshooting

**Composer gagal install** -- Pastikan PHP version >= 8.4 dan semua extensions terinstall.

**Halaman blank/500** -- Cek Apache error log. Pastikan mod_rewrite aktif dan AllowOverride di-set ke All.

**Database connection error** -- Verifikasi credential di `dsnSource.{STAGE}.xml` dan pastikan MySQL service berjalan.

**MeekroDB error** -- Pastikan 3 baris konfigurasi sudah ditambahkan ke `db.class.php`.

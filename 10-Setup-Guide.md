# Setup Guide

Panduan instalasi dan konfigurasi phpVB untuk development environment.

---

## Setup via AI Coding Agent (Recommended)

Jika di server sudah tersedia **AI coding agent** (Claude Code, Gemini CLI, OpenClaw, dll), cukup minta agent yang menjalankan seluruh proses setup. Agent akan membaca instruksi lengkap dan menanyakan informasi yang diperlukan (domain, database credentials, stage).

**Cara pakai (contoh Claude Code):**

```bash
claude
# Lalu ketik: "install phpVB di server ini"
```

Agent akan membaca file-file panduan berikut secara otomatis:

| File | Isi |
|------|-----|
| `4AGENT.md` | Panduan lengkap install & update framework + aplikasi pihak ketiga |
| `core/scripts/_dsnSource.dev.xml` | Template koneksi database |
| `core/scripts/_htaccess` | Template Apache rewrite rules |
| `core/scripts/_config.dev.xml` | Template config per-stage |
| `core/config/index.php` | Logika penentuan STAGE dari domain |
| `core/lib/dsnSource.php` | Logika koneksi database (format tag XML) |

**Permission yang dibutuhkan:**

- **Read/write** ke folder `phpVB/` (untuk membuat file config, dsnSource, .htaccess)
- **Execute** `composer install` (untuk install dependencies)
- **MySQL access** (untuk setup database — agent akan minta credentials)
- **Apache config** (opsional — jika perlu buat VirtualHost, butuh sudo)

**Yang akan dilakukan agent:**

1. Tanya domain, stage, dan database credentials
2. Jalankan `composer install`
3. Daftarkan domain di `config.{STAGE}.xml`
4. Buat `public/.htaccess` dari template
5. Buat `dsnSource.{STAGE}.xml` untuk semua app yang butuh DB
6. Verifikasi instalasi

> Jika tidak pakai AI coding agent, ikuti panduan manual di bawah.

---

## Prasyarat (Manual Setup)

- PHP >= 8.4
- MySQL/MariaDB
- Apache dengan mod_rewrite
- Composer 2.x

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

> **Note:** Tidak perlu edit file vendor apapun. MeekroDB v2.5.2 sudah kompatibel dengan PHP 8.4 out-of-the-box.

### 4. Buat public/.htaccess

File `public/.htaccess` di-gitignore, harus dibuat manual. Copy dari template:

```bash
copy core\scripts\_htaccess public\.htaccess
```

Isi file:

```apache
RewriteEngine on

RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.+)$ index.php/$1 [NC,L]
```

### 5. Setup Database

Buat database di MySQL, lalu import schema:

```bash
mysql -u root -p -e "CREATE DATABASE gov2_dev CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;"
mysql -u root -p gov2_dev < apps/home/sql/sql.sql
```

### 6. Konfigurasi Domain (STAGE)

STAGE ditentukan secara dinamis dari `core/config/index.php` dengan mencocokkan `$_SERVER["SERVER_NAME"]` terhadap tag `<domain>` di file `config.{STAGE}.xml`.

Edit `core/config/config.dev.xml` (atau buat dari template `core/scripts/_config.dev.xml`), tambahkan domain di blok `<domain>`:

```xml
<domain>
    <gov2core.local>home</gov2core.local>
</domain>
```

Value `home` = app default yang diload saat domain diakses.

**Jika pakai stage `local`**: pastikan `local` ada di array `$stages` di `core/config/index.php` line 13:

```php
$stages = array('local', 'dev');
```

Dan file `config.local.xml` harus ada di `core/config/`.

### 7. Konfigurasi DSN (Database Connection)

File `dsnSource.{STAGE}.xml` di-gitignore (`**/dsn*.xml`), harus dibuat manual.

Copy template dan edit:

```bash
copy core\scripts\_dsnSource.dev.xml apps\home\xml\dsnSource.dev.xml
```

Edit file — ganti placeholder sesuai database:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<list>
	<dsn>
		<name>master</name>
		<host>localhost</host>
		<user>root</user>
		<pass>password_anda</pass>
		<db>gov2_dev</db>
	</dsn>
	<dsn>
		<name>gov2core.local</name>
		<host>localhost</host>
		<user>root</user>
		<pass>password_anda</pass>
		<db>gov2_dev</db>
	</dsn>
</list>
```

**Penting**:
- Root element: `<list>` (bukan `<dsn>`)
- Tag: `<name>`, `<host>`, `<user>`, `<pass>`, `<db>` (bukan `<hostname>`, `<username>`, dll)
- **Harus 2 entry**: `master` + hostname domain (harus persis sama dengan tag di `<domain>` config XML)
- **Jangan commit** file ini

Untuk app lain yang pakai database sama, buat file share:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<list>
  <share>home</share>
</list>
```

Simpan di `apps/{appID}/xml/dsnSource.dev.xml` untuk setiap app yang butuh DB:
`gov2login`, `gov2wilayah`, `gov2instansi`, `gov2option`, `gov2survey`, `gov2pipe`, `components`.

### 8. Setup Domain Lokal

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

### 9. Jalankan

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

### 5. Clone & Install Dependencies

```bash
cd /var/www
git clone https://github.com/wibisastro/phpVB.git
cd phpVB
composer install
```

> **Note:** Tidak perlu edit file vendor apapun. MeekroDB v2.5.2 sudah kompatibel dengan PHP 8.4 out-of-the-box.

### 6. Buat public/.htaccess

```bash
cp core/scripts/_htaccess public/.htaccess
```

### 7. Setup Database

```bash
mysql -u root -p -e "CREATE DATABASE gov2_dev CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;"
mysql -u root -p gov2_dev < apps/home/sql/sql.sql
```

### 8. Konfigurasi Domain (STAGE) & DSN

Sama seperti di Windows:

1. Edit `core/config/config.dev.xml` — tambahkan domain di `<domain>` block
2. Copy template DSN dan edit:

```bash
cp core/scripts/_dsnSource.dev.xml apps/home/xml/dsnSource.dev.xml
# Edit: ganti user, pass, db, dan nama domain
```

3. Buat file share untuk app lain:

```bash
SHARE='<?xml version="1.0" encoding="UTF-8"?>
<list>
  <share>home</share>
</list>'

for app in gov2login gov2wilayah gov2instansi gov2option gov2survey gov2pipe components; do
    echo "$SHARE" > "apps/$app/xml/dsnSource.dev.xml"
done
```

Lihat section Windows langkah 6-7 untuk detail format XML.

### 9. Setup Domain Lokal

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

### 10. Set Permissions

```bash
sudo chown -R www-data:www-data /var/www/phpVB
sudo chmod -R 755 /var/www/phpVB
```

### 11. Jalankan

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

Cek juga dsnSource lengkap:

```bash
for app in home gov2login gov2wilayah gov2instansi gov2option gov2survey gov2pipe components; do
    FILE="apps/$app/xml/dsnSource.dev.xml"
    [ -f "$FILE" ] && echo "OK  $FILE" || echo "MISSING  $FILE"
done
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
DB_NAME=gov2_dev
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
>
> Untuk memakai Supabase sebagai datasource CRUD per-app (tier 3), yang dipakai adalah entri DSN XML `<driver>supabase</driver>` — bukan env di atas. Lihat [21-Data-Tiers](21-Data-Tiers).

### XML Config per-Environment

phpVB menggunakan XML config per-environment. STAGE ditentukan **secara dinamis** oleh `core/config/index.php` — mencocokkan hostname request (`$_SERVER["SERVER_NAME"]`) terhadap tag `<domain>` di `config.{STAGE}.xml`.

| File | Environment |
|------|-------------|
| `config.local.xml` | Development lokal (`display_errors ON`, bypass auth) |
| `config.dev.xml` | Server development (`display_errors ON`, auth penuh) |
| `config.prod.xml` | Production |

File DSN per-environment:

| File | Environment |
|------|-------------|
| `dsnSource.local.xml` | Development lokal |
| `dsnSource.dev.xml` | Server development |
| `dsnSource.prod.xml` | Production |

> Semua file `dsnSource*.xml` di-gitignore (`**/dsn*.xml`). Harus dibuat manual di setiap environment.

### Template Files

Template konfigurasi tersedia di `core/scripts/` (masuk git):

| Template | Salin ke | Keterangan |
|----------|---------|------------|
| `_dsnSource.dev.xml` | `apps/{appID}/xml/dsnSource.dev.xml` | Koneksi database |
| `_htaccess` | `public/.htaccess` | Apache rewrite rules |
| `_config.dev.xml` | `core/config/config.dev.xml` | Config stage (perlu tambah `<domain>`) |
| `_menu.dev.xml` | `apps/{appID}/xml/menu.dev.xml` | Menu sidebar |

---

## Troubleshooting

**Composer gagal install** -- Pastikan PHP version >= 8.4 dan semua extensions terinstall (`php8.4 -m`).

**`Undefined constant "STAGE"`** -- Domain belum terdaftar di `config.{STAGE}.xml`. Tambahkan hostname di blok `<domain>`. Lihat juga array `$stages` di `core/config/index.php` line 13.

**`UnConfiguredDomain:{hostname}`** -- Hostname request tidak cocok dengan domain manapun di config XML.

**`NoDSNConfigFile: apps/{app}/xml/dsnSource.dev.xml tidak ditemukan`** -- File dsnSource belum dibuat. Copy dari `core/scripts/_dsnSource.dev.xml` dan edit credentials.

**`DSNEntryNotFound: Entry '{name}' tidak ditemukan`** -- Tag `<name>` di dsnSource tidak cocok dengan hostname. Pastikan ada entry `<name>` yang persis sama dengan hostname domain.

**Halaman blank/500** -- Cek Apache error log. Pastikan `mod_rewrite` aktif, `AllowOverride All`, dan `public/.htaccess` ada.

**Database connection error** -- Verifikasi credential di `dsnSource.{STAGE}.xml` dan pastikan MySQL service berjalan.

**404 pada semua route** -- Pastikan `public/.htaccess` ada (file ini di-gitignore, harus dibuat manual dari template `core/scripts/_htaccess`).

---

## Catatan Upgrade dari Versi Lama

Jika sebelumnya pernah menambahkan 3 baris static property ke `vendor/sergeytsalkov/meekrodb/db.class.php`:

```php
public static $error_handler;
public static $throw_exception_on_error;
public static $throw_exception_on_nonsql_error;
```

**Ini sudah tidak diperlukan lagi.** MeekroDB v2.5.2 (locked di `composer.lock`) sudah tidak menggunakan property-property tersebut. Error handling sudah diganti ke PDO exceptions + hooks. Cukup jalankan `composer install` tanpa edit vendor.

Jika masih ada sisa editan dari versi lama:

```bash
# Reset vendor ke versi asli
rm -rf vendor
composer install
```

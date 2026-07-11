# Quick Start Guide

Panduan cepat untuk memulai development dengan phpVB Framework.

## Prerequisites

- **PHP** 8.4 atau lebih tinggi
- **MySQL/MariaDB** 5.7+
- **Apache** dengan mod_rewrite
- **Composer** untuk dependency management
- **Node.js & npm** (opsional, untuk Vue.js development)

## Installation

### 1. Clone Repository

```bash
git clone https://github.com/wibisastro/phpVB.git
cd phpVB
```

### 2. Install Dependencies

```bash
composer install
```

### 3. Configure Environment

Copy dan edit config file sesuai environment:

```bash
cp core/config/config.local.xml.example core/config/config.local.xml
```

Edit `config.local.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<config>
    <secure>false</secure>
    <webroot>/</webroot>
    
    <domain>
        <localhost dsn="master" level="0" id="0" table="" shift="ALL">
            home
        </localhost>
    </domain>
    
    <platform>
        <ssonode>http://sso.localhost</ssonode>
        <apikey>http://sso.localhost/gov2api</apikey>
    </platform>
</config>
```

### 4. Setup Environment Variables (Opsional)

Buat file `.env` di root project untuk konfigurasi modern (v5.0.2+):

```bash
cp .env.example .env
```

```env
# Database (alternatif dari XML DSN)
DB_HOST=localhost
DB_USER=phpvb_user
DB_PASSWORD=your_password
DB_DATABASE=phpvb_db
DB_PORT=3306

# Opsional: Supabase, OpenAI, dll
# SUPABASE_URL=https://xxx.supabase.co
# SUPABASE_ANON_KEY=eyJ...
```

> **Catatan:** `.env` bersifat opsional. Konfigurasi XML DSN tetap didukung untuk backward compatibility.
>
> App juga bisa jalan **tanpa database** (tier statis) atau di atas **Supabase/PostgREST** — datasource dipilih per-app lewat DSN XML, lihat [21-Data-Tiers](21-Data-Tiers).

### 5. Setup Database

Buat database dan user:

```sql
CREATE DATABASE phpvb_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'phpvb_user'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON phpvb_db.* TO 'phpvb_user'@'localhost';
FLUSH PRIVILEGES;
```

Configure DSN di `apps/home/xml/dsnSource.local.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<list>
    <dsn>
        <name>master</name>
        <host>localhost</host>
        <user>phpvb_user</user>
        <pass>your_password</pass>
        <db>phpvb_db</db>
        <port>3306</port>
    </dsn>
</list>
```

### 5. Configure Apache

Arahkan DocumentRoot ke `public/`:

```apache
<VirtualHost *:80>
    ServerName localhost
    DocumentRoot /path/to/phpVB/public
    
    <Directory /path/to/phpVB/public>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

Pastikan `.htaccess` di `public/` aktif:

```apache
RewriteEngine on
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.+)$ index.php/ [NC,L]
```

### 6. Import Database Schema

```bash
mysql -u phpvb_user -p phpvb_db < core/scripts/schema.sql
```

### 7. Test Installation

Akses `http://localhost` di browser. Anda harus melihat home page phpVB.

## Creating Your First App

### 1. Create App Directory Structure

```bash
mkdir -p apps/myapp/{model,view,xml,json,vue}
```

### 2. Create Model (`apps/myapp/model/index.php`)

```php
<?php namespace App\myapp\model;

class index extends \Gov2lib\document {
    function __construct () {
        $this->templateDir = __DIR__."/../view";
        $path = explode("\\", __CLASS__);
        $this->className = $path[sizeof($path)-1];
        $this->controller = __DIR__."/../".$this->className.".php";
    }
}
```

### 3. Create Controller (`apps/myapp/index.php`)

```php
<?php namespace App\myapp;

class index {
    function __construct () {
        global $self;
        $self->takeAll("components");
    }

    function index () {
        global $self, $doc;
        $self->take("components", "gov2nav", "setDefaultNav");
        $doc->body("pageTitle", 'My First App');
        $self->content();
    }
}
```

### 4. Create View (`apps/myapp/view/index.html`)

```html
<div class="container">
    <h1 class="title">{{ pageTitle }}</h1>
    <p class="subtitle">Welcome to my first phpVB application!</p>
    
    <div class="box">
        <p>This is a simple example page.</p>
    </div>
</div>
```

### 5. Create Routes (`apps/myapp/xml/route.xml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<list>
    <route>
        <method>GET</method>
        <uri>/myapp</uri>
        <handler>myapp\model\index</handler>
    </route>
</list>
```

### 6. Add to Config

Edit `core/config/config.local.xml`, tambahkan domain:

```xml
<domain>
    <localhost dsn="master" level="0" id="0" table="" shift="ALL">
        home
    </localhost>
    <myapp.localhost dsn="master" level="0" id="0" table="" shift="ALL">
        myapp
    </myapp.localhost>
</domain>
```

### 7. Test Your App

Akses `http://localhost/myapp` atau `http://myapp.localhost`

## Creating CRUD App

### 1. Create Database Table

```sql
CREATE TABLE items (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(255) NOT NULL,
    kategori VARCHAR(100),
    jumlah INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 2. Create Model with CRUD

```php
<?php namespace App\myapp\model;

use DB;

class crud extends \Gov2lib\crudModel {
    function __construct ($_dsn="") {
        global $config;
        $this->templateDir = __DIR__."/../view";
        $path = explode("\\", __CLASS__);
        $this->className = $path[sizeof($path)-1];
        $this->controller = __DIR__."/../".$this->className.".php";
        $this->tbl = new \stdClass();
        parent::__construct(trim($config->domain->attr['dsn']));
        $this->tbl->table = "items";
    }

    function loadTable(): void {
        $GLOBALS['vueData']['geturl'] = '/myapp/crud';
        $GLOBALS['vueData']['itemPerPage'] = 50;
        $GLOBALS['vueData']['interval'] = array(50, 100, 200);
    }

    function getRecords($scroll, $data="") {
        $scrolled = $this->scroll($scroll);
        try {
            $_query = "SELECT * FROM {$this->tbl->table} ORDER BY id DESC LIMIT $scrolled";
            return DB::query($_query);
        } catch (\MeekroDBException $e) {
            $this->exceptionHandler($e->getMessage());
        }
    }
}
```

### 3. Create Controller with CRUD Actions

```php
<?php namespace App\myapp;

class crud {
    function __construct () {
        global $self;
        $self->takeAll("components");
    }

    function index () {
        global $self, $doc;
        $self->ses->authenticate('member');
        $self->take("components", "gov2nav", "setDefaultNav");
        $doc->body("pageTitle", 'Items Management');
        $self->loadTable();
        $self->gov2notification->content();
        $self->content();
        $self->gov2pagination->content();
    }

    function browse ($vars) {
        global $self, $doc;
        $data = $self->getRecords($vars['scroll']);
        return $doc->responseGet($data);
    }

    function count ($vars) {
        global $self, $doc;
        $data = $self->doCountChildren();
        return $doc->responseGet($data);
    }

    function read ($vars) {
        global $self, $doc;
        $data = $self->doRead($vars['id']);
        return $doc->responseGet($data);
    }

    function add ($data) {
        global $self, $doc;
        $_id = $self->doAdd($data);
        return $doc->response("is-success", "refreshTable", $_id);
    }

    function update ($data) {
        global $self, $doc;
        $self->doUpdate($data);
        return $doc->response("is-success", "refreshTable");
    }

    function del ($data) {
        global $self, $doc;
        $self->doDel($data['id']);
        return $doc->response("is-success", "refreshTable");
    }
}
```

### 4. Create View with Table

```html
<div class="container">
    <h1 class="title">{{ pageTitle }}</h1>
    
    <div id="app">
        <!-- Vue.js powered table will be here -->
        {% include('@components/gov2table.html') %}
    </div>
</div>
```

### 5. Add CRUD Routes

```xml
<?xml version="1.0" encoding="UTF-8"?>
<list>
    <route>
        <method>GET</method>
        <uri>/myapp/crud</uri>
        <handler>myapp\model\crud</handler>
    </route>
    <route>
        <method>GET</method>
        <uri>/myapp/crud/{cmd}[/{id}]</uri>
        <handler>myapp\model\crud</handler>
    </route>
    <route>
        <method>GET</method>
        <uri>/myapp/crud/{cmd}/{scroll}/[{id}]</uri>
        <handler>myapp\model\crud</handler>
    </route>
    <route>
        <method>POST</method>
        <uri>/myapp/crud</uri>
        <handler>myapp\model\crud</handler>
    </route>
</list>
```

### 6. Test CRUD

Akses `http://localhost/myapp/crud`

## Next Steps

- 📖 [Architecture Overview](03-Architecture) - Understand the framework structure
- 🎨 [Working with Templates](05-Templates) - Customize views
- 🔐 [Authentication Guide](07-Authentication) - Setup user login
- 🗄️ [Database Guide](06-Database) - Work with databases
- 🧩 [Components](08-Components) - Use reusable components

## Common Issues

### Apache Rewrite Not Working

Pastikan `mod_rewrite` enabled:

```bash
sudo a2enmod rewrite
sudo systemctl restart apache2
```

### Permission Issues

Set proper permissions:

```bash
chmod -R 755 public/
chmod -R 775 apps/
```

### Database Connection Failed

Cek kredensial di `apps/{app}/xml/dsnSource.{stage}.xml`

### 404 on All Routes

Cek `public/.htaccess` ada dan Apache `AllowOverride All` enabled.

## Development Tips

1. **Use Environment Stages**: Gunakan config yang berbeda untuk `local`, `dev`, dan `prod`
2. **Enable Error Reporting**: Tambahkan `?error=all` di URL untuk development
3. **Watch Logs**: Check Apache error logs untuk debugging
4. **Use Components**: Manfaatkan komponen yang sudah ada di `apps/components/`
5. **Follow Naming Conventions**: Ikuti PSR-4 dan naming conventions framework

## Resources

- [GitHub Repository](https://github.com/your-org/phpVB)
- [Complete Documentation](00-Documentation-Index)
- [API Reference](10-API-Reference)
- [Troubleshooting](12-Troubleshooting)

# Architecture Overview

Penjelasan lengkap tentang arsitektur phpVB Framework.

## Hybrid Rendering: Prinsip Utama

phpVB menggunakan arsitektur **Hybrid Rendering** — sebuah pembagian tanggung jawab yang jelas antara server dan client:

| Layer | Teknologi | Tanggung Jawab |
|-------|-----------|----------------|
| **Server-Side** | PHP + Twig | Layout halaman (header, sidebar, footer, breadcrumb), routing, autentikasi, struktur HTML awal |
| **Client-Side** | Vue.js + Axios | Konten interaktif (tabel data, form, modal, notifikasi), fetch data via AJAX, reaktivitas UI |
| **API** | PHP Controller | Endpoint JSON untuk operasi CRUD, dipanggil oleh Vue via AJAX |

### Mengapa Bukan SPA (Single Page Application)?

phpVB secara sadar memilih hybrid rendering daripada SPA murni karena pertimbangan berikut:

1. **SDM terbatas di daerah.** Developer yang hanya menguasai PHP+HTML tetap bisa membuat halaman baru dengan Twig tanpa menyentuh Vue. Vue hanya ditambahkan saat butuh interaktivitas.

2. **Hosting sederhana.** Shared hosting PHP + MySQL sudah cukup. Tidak perlu Node.js server, tidak perlu build pipeline di production, tidak perlu CDN untuk SPA assets.

3. **Layanan publik & SEO.** Halaman server-rendered langsung bisa dibaca search engine dan ditampilkan tanpa menunggu JavaScript. Penting untuk portal publik yang harus accessible.

4. **Debugging mudah.** Masalah layout → periksa Twig template. Masalah data/interaksi → periksa Vue component dan PHP API. Pemisahan ini mempercepat troubleshooting.

5. **Progressive enhancement.** Halaman tetap berfungsi dengan HTML dasar dari Twig. Vue memperkaya pengalaman di atasnya — bukan menggantikan.

### Alur Hybrid Rendering

```
┌─ User mengklik link ─────────────────────────────────────────────┐
│                                                                   │
│  1. Browser mengirim HTTP request ke server PHP                   │
│  2. PHP Router mencocokkan URL → Controller dipanggil             │
│  3. Controller: autentikasi, siapkan data, daftarkan template     │
│  4. Twig merender layout lengkap:                                 │
│     ┌─────────────────────────────────────────────────┐           │
│     │  <header> Navigation, user info </header>       │ ← Twig   │
│     │  <sidebar> Menu, breadcrumb </sidebar>          │ ← Twig   │
│     │  <main>                                         │           │
│     │    <div id="app">                               │           │
│     │      <gov2table :geturl="..."></gov2table>      │ ← Vue    │
│     │      <gov2pagination></gov2pagination>          │ ← Vue    │
│     │    </div>                                       │           │
│     │  </main>                                        │           │
│     │  <footer> Copyright info </footer>              │ ← Twig   │
│     └─────────────────────────────────────────────────┘           │
│  5. Browser menerima HTML lengkap — layout langsung tampil        │
│  6. Vue.js mount pada <div id="app">                              │
│  7. Vue fetch data via AJAX: GET /myapp/crud/browse/1             │
│  8. PHP API mengembalikan JSON                                    │
│  9. Vue merender konten interaktif di dalam placeholder           │
│  10. User berinteraksi → Vue handle reaktif tanpa reload          │
└───────────────────────────────────────────────────────────────────┘
```

### Kapan Pakai Twig vs Vue?

| Kebutuhan | Gunakan | Contoh |
|-----------|---------|--------|
| Struktur halaman tetap | **Twig** | Header, sidebar, footer, breadcrumb |
| Konten statis per halaman | **Twig** | Judul, deskripsi, instruksi |
| Tabel data dinamis | **Vue** | Browse records, sort, filter |
| Form interaktif | **Vue** | Input dengan validasi real-time, multi-step |
| Notifikasi/toast | **Vue** | Success/error message setelah operasi |
| Pagination | **Vue** | Navigasi halaman data tanpa reload |
| Modal/dialog | **Vue** | Confirm delete, edit form popup |
| Portal publik (SEO) | **Twig** | Landing page, informasi layanan |

## Framework Architecture (MVC)

phpVB menggunakan pola MVC (Model-View-Controller) dengan beberapa enhancement untuk aplikasi government:

```
┌─────────────────────────────────────────────────────────┐
│                    HTTP Request                         │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│              public/index.php (Entry Point)             │
│  • session_start(), CORS headers                        │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│        Application::create() → boot() [v2.0.2]         │
│  • DI Container: register all core services             │
│  • AppConfig: load .env + XML config                    │
│  • ExceptionHandler: register global handler            │
│  • Populate legacy globals ($config, $publickey, STAGE) │
│                                                         │
│  (Legacy path: core/init/index.php still supported)     │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│          Application::run() [v2.0.2]                    │
│  • Request::createFromGlobals()                         │
│  • Router::loadRoutesFromXml()                          │
│  • Router::dispatch() → RouteResult                     │
│  • Resolve handler & controller                         │
│  • Inject Session/Options/Survey                        │
└─────────┬──────────────────────┬────────────────────────┘
          │                      │
┌─────────▼──────────┐  ┌────────▼───────────┐
│  Model Instance    │  │  Session/Options   │
│  • DB connection   │  │  • JWT session     │
│  • Table mapping   │  │  • RBAC auth       │
│  • Business logic  │  │  • Options API     │
└─────────┬──────────┘  └────────┬───────────┘
          │                      │
┌─────────▼──────────────────────▼───────────────────────┐
│            Controller (Command Dispatch)                │
│  • Authentication check                                 │
│  • Execute business logic                               │
│  • Prepare response data                                │
└─────────┬───────────────────────────────────────────────┘
          │
┌─────────▼───────────────────────────────────────────────┐
│                    Response                             │
│  • Page: render() via Twig                              │
│  • AJAX: Response::json() / Response::success()         │
└─────────────────────────────────────────────────────────┘
```

## Directory Structure

```
phpVB/
├── apps/                    # Aplikasi modules
│   ├── components/          # Reusable UI components (7 komponen)
│   │   ├── model/           # Component models
│   │   ├── view/            # Component templates
│   │   ├── vue/             # Vue.js components
│   │   └── xml/             # Routes, config
│   ├── home/                # Default home app
│   ├── gov2login/           # Authentication & user management
│   ├── gov2option/          # Options/services management
│   ├── gov2survey/          # Survey/questionnaire
│   └── {your-app}/          # Your custom apps
│
├── core/                    # Framework core
│   ├── config/              # Environment configuration
│   │   ├── index.php        # Stage detection
│   │   ├── config.*.xml     # Per-stage configs
│   │   ├── route.xml        # Global routes
│   │   └── menu.*.xml       # Navigation menus
│   ├── init/                # Bootstrap files
│   │   ├── index.php        # Main bootstrap
│   │   ├── route.php        # Route dispatcher
│   │   └── template.php     # Twig setup
│   ├── lib/                 # Core library (Gov2lib namespace)
│   │   ├── Application.php  # Bootstrap class (v2.0.2)
│   │   ├── helpers.php      # Global helper functions (v2.0.1)
│   │   ├── Container/       # DI Container (v2.0.2)
│   │   │   ├── Container.php
│   │   │   └── ServiceProvider.php
│   │   ├── Contracts/       # Interfaces (v2.0.2)
│   │   │   ├── ConfigInterface.php
│   │   │   ├── DatabaseInterface.php
│   │   │   ├── SessionInterface.php
│   │   │   ├── RouterInterface.php
│   │   │   ├── RendererInterface.php
│   │   │   ├── RouteResult.php
│   │   │   └── RouteStatus.php
│   │   ├── Http/            # HTTP layer (v2.0.2)
│   │   │   ├── Request.php
│   │   │   ├── Response.php
│   │   │   ├── Router.php
│   │   │   └── ExceptionHandler.php
│   │   ├── Config/          # Config system (v2.0.2)
│   │   │   ├── AppConfig.php
│   │   │   └── DatabaseConfig.php
│   │   ├── Enums/           # PHP 8.1 Enums (v2.0.1)
│   │   │   ├── UserRole.php
│   │   │   ├── UserStatus.php
│   │   │   ├── HttpMethod.php
│   │   │   └── NotificationType.php
│   │   ├── Exceptions/      # Typed exceptions (v2.0.1)
│   │   │   ├── HttpException.php
│   │   │   ├── AuthenticationException.php
│   │   │   ├── AuthorizationException.php
│   │   │   ├── ValidationException.php
│   │   │   ├── NotFoundException.php
│   │   │   ├── ConfigException.php
│   │   │   └── DatabaseException.php
│   │   ├── document.php     # Page management (legacy)
│   │   ├── dsnSource.php    # Database connection (legacy)
│   │   ├── crudModel.php    # CRUD base class (legacy)
│   │   ├── gov2session.php  # Session & auth (legacy)
│   │   ├── gov2option.php   # Options API
│   │   ├── gov2survey.php   # Survey API
│   │   └── ...              # Other core classes
│   ├── template/            # Twig themes (semua berbasis Bootstrap 5)
│   │   ├── cube/            # Template "cube" (default)
│   │   └── general/         # Fallback templates
│   └── scripts/             # SQL migrations, build scripts
│
├── public/                  # Web root (Apache DocumentRoot)
│   ├── index.php            # Single entry point
│   ├── .htaccess            # URL rewriting
│   ├── css/, js/, img/      # Static assets
│   └── fonts/               # Web fonts
│
├── vendor/                  # Composer dependencies
├── composer.json            # Dependency manifest
└── README.md                # Setup instructions
```

## Core Components

### 1. Entry Point (`public/index.php`)

Single entry point untuk semua request:

```php
<?php
session_start();

// CORS headers
header('Access-Control-Allow-Origin: *');
header('Access-Control-Allow-Methods: GET, POST, OPTIONS');

// Bootstrap framework
require_once "../core/init/index.php";
```

### 2. Configuration System (`core/config/` + `core/lib/Config/`)

#### Convention over Configuration — Penamaan

phpVB membedakan **nama app** (folder) dan **nama MVC** (file resource):

- **Nama app** = nama folder di `apps/`, contoh: `gov2wilayah`. Prefix `gov2` menandakan modul bawaan framework.
- **Nama MVC** = nama resource yang konsisten di semua layer, contoh: `wilayah`.

```
apps/gov2wilayah/                   # Nama app — identitas modul
├── wilayah.php                     # Controller — nama resource
├── model/wilayah.php               # Model — nama sama
├── view/wilayah.html               # Template — nama sama
├── vue/wilayah.vue                 # Vue component — nama sama → <wilayah>
├── json/wilayah.json               # Form fields — nama sama
├── sidepanel.php                   # Controller lain (resource berbeda)
├── model/sidepanel.php             # Model — nama sama dengan controller-nya
└── xml/
    ├── route.xml                   # Route: /{app}/{resource}/{cmd}
    ├── dbTables.xml                # Tabel di-map otomatis
    └── dsnSource.{stage}.xml       # DB config per stage
```

**Cara framework menghubungkan:** nama class di model (diambil dari `__CLASS__`) otomatis menentukan controller file (`../{className}.php`), template (`view/{className}.html`), dan URL prefix (`/{pageID}/{className}`). Developer tidak perlu mengonfigurasi hubungan ini secara manual.

**URL yang dihasilkan:** `/{app}/{resource}/{cmd}` → `/gov2wilayah/wilayah/browse`

Satu app bisa punya beberapa resource — masing-masing dengan controller, model, dan view sendiri, tapi semua dalam satu folder app yang sama.

#### Environment Detection — Convention over Configuration

phpVB menganut prinsip **Convention over Configuration** untuk stage detection. Pengembang **tidak perlu mengonfigurasi stage secara manual** — cukup tentukan nama domain, dan phpVB otomatis mengenali stage-nya berdasarkan konvensi.

#### Cara Kerja: Domain di File Config = Stage

Konvensinya sederhana: **taruh domain di file config yang sesuai stage-nya.**

- Domain dev → daftarkan di `config.dev.xml`
- Domain prod → daftarkan di `config.prod.xml`

phpVB otomatis mendeteksi stage dari file mana yang memuat domain tersebut.

#### Urutan Deteksi (Priority)

```
1. Domain "localhost"    → otomatis stage "local"
2. XML multi-domain      → stage dari nama file config
3. Fallback              → stage "dev" (domain belum terdaftar)
```

- **Rule 1** — `localhost` selalu `local`, tanpa konfigurasi apapun.
- **Rule 2** — phpVB **scan otomatis** semua file `config.*.xml` di folder config. Stage ditentukan dari file config mana yang memuat domain itu. Tidak perlu daftarkan stage di array — cukup buat file `config.{stage}.xml` dan phpVB otomatis mengenalinya. Ini juga mendukung **multi-domain** (lihat bagian di bawah).
- **Rule 3** — fallback ke `dev`. Domain yang belum terdaftar dianggap masih pengembangan. Untuk naik ke `prod`, daftarkan domain di `config.prod.xml`.

#### Contoh Skenario

Misal domain produksi: `bandung.kota2.web.id`

| Skenario | Yang dilakukan pengembang | Stage |
|----------|--------------------------|-------|
| Develop di laptop | Buka `localhost` | `local` (rule 1) |
| Server staging | Daftarkan `ayam.gov2.web.id` di `config.dev.xml` | `dev` (rule 2) |
| Go live | Daftarkan `bandung.kota2.web.id` di `config.prod.xml` | `prod` (rule 2) |
| Domain baru belum didaftarkan | — | `dev` (rule 3, fallback) |

**Convention over Configuration:** pengembang tidak perlu mengonfigurasi stage secara eksplisit — cukup taruh domain di file config yang benar, phpVB tahu stage-nya.

#### Konfigurasi Per-Stage (config.{stage}.xml)

Setiap stage punya file konfigurasi sendiri (`config.local.xml`, `config.dev.xml`, `config.prod.xml`) untuk menyimpan setting seperti platform URL, API key, dan lain-lain.

**Modern (v2.0.2) — AppConfig:**

```php
$config = new \Gov2lib\Config\AppConfig($configDir, $_SERVER['SERVER_NAME']);
$stage = $config->getStage();         // 'local', 'dev', 'prod'
$host = $config->get('database.host'); // dot-notation access
```

#### Multi-Domain: Satu Instance, Banyak Domain

phpVB mendukung skenario **multi-domain** — satu instance framework melayani banyak domain sekaligus, masing-masing dengan konfigurasi sendiri. Ini adalah salah satu keunggulan utama phpVB: pendekatan **single source** yang mengurangi kerumitan infrastruktur.

##### Mengapa Single Source?

Tanpa multi-domain, setiap daerah/instansi perlu install phpVB terpisah:

```
Pendekatan konvensional (banyak instance):
  /var/www/bandung/    ← install phpVB sendiri
  /var/www/bogor/      ← install phpVB sendiri
  /var/www/jabar/      ← install phpVB sendiri
  ⚠️ Update framework? Harus patch satu-satu.
  ⚠️ Bug fix? Deploy ke semua instance.

Pendekatan phpVB (single source):
  /var/www/phpVB/      ← satu install
  ├── apps/
  │   ├── home/        ← landing page (semua domain)
  │   ├── gov2login/   ← login (semua domain)
  │   ├── apbn/        ← aplikasi APBN (khusus jabar.prov.web.id)
  │   └── kependudukan/← aplikasi kependudukan (khusus bandung/bogor)
  ✓ Update framework? Satu kali, semua domain ikut.
  ✓ Bug fix? Satu deploy, selesai.
```

##### Konfigurasi Domain

Daftarkan setiap domain di bagian `<domain>` pada `config.{stage}.xml`:

```xml
<!-- config.prod.xml -->
<domain>
    <bandung.kota2.web.id level="kab" id="3273">subsidibbm</bandung.kota2.web.id>
    <sumenep.kab.web.id level="kab" id="3529">sdi</sumenep.kab.web.id>
    <jabar.prov.web.id level="prov" id="32">home</jabar.prov.web.id>
</domain>
```

| Bagian | Fungsi |
|--------|--------|
| Element name | Nama domain |
| Element value | **Landing page** — app yang muncul ketika user akses root domain (tidak harus `home`) |
| `level` | Level awal pemilihan wilayah: `prov`, `kab`, atau `kec` |
| `id` | Kode wilayah menurut kode Kemendagri (Dagri) |

**Landing page per domain bisa berbeda.** Element value menentukan app mana yang ditampilkan ketika user membuka domain tanpa path — misal `https://bandung.kota2.web.id/` langsung masuk ke app `subsidibbm`, sementara `https://sumenep.kab.web.id/` langsung masuk ke app `sdi`. Ini memungkinkan setiap daerah punya "pintu masuk" yang sesuai dengan layanan utamanya, tanpa perlu redirect atau konfigurasi tambahan di web server.

##### Alur Request: Domain → App → Database

Berikut alur lengkap bagaimana phpVB menentukan app dan database dari domain:

```
Browser: https://bandung.kota2.web.id/kependudukan/crud/browse/1
         ─────────────────────────── ───────────── ──── ──────────
         domain                      app (pageID)  cmd  parameter

┌─ 1. Stage Detection (core/config/index.php) ──────────────────────────┐
│  Domain: bandung.kota2.web.id                                          │
│  → bukan localhost                                                     │
│  → scan config.*.xml → ditemukan di config.prod.xml → STAGE = "prod" │
│  → load domain attributes: level="kab", id="3273"                    │
│  → $config->domain->attr['dsn'] = $_SERVER["SERVER_NAME"]            │
└────────────────────────────────────────────────────────────────────────┘
         │
┌─ 2. Routing (core/init/route.php) ────────────────────────────────────┐
│  URI: /kependudukan/crud/browse/1                                      │
│  → pageID = "kependudukan"                                             │
│  → load apps/kependudukan/xml/route.xml                               │
│  → dispatch ke controller: kependudukan\model\crud → method browse    │
│                                                                        │
│  (Jika URI = "/" → pageID = default app dari domain = "home")         │
└────────────────────────────────────────────────────────────────────────┘
         │
┌─ 3. Database Connection (core/lib/dsnSource.php) ─────────────────────┐
│  Model constructor memanggil:                                          │
│    parent::__construct($config->domain->attr['dsn'])                  │
│                            ↓                                           │
│                 dsn = "bandung.kota2.web.id"                           │
│                                                                        │
│  connectDB("bandung.kota2.web.id") membaca:                            │
│    apps/kependudukan/xml/dsnSource.prod.xml                           │
│                                                                        │
│  Mencari entry <dsn> dengan <name>bandung.kota2.web.id</name>         │
│    → host, user, pass, db → koneksi MySQL                             │
└────────────────────────────────────────────────────────────────────────┘
```

##### Bagaimana App Tahu Milik Domain Mana?

Kunci multi-domain ada di file `dsnSource.{stage}.xml` di folder `xml/` masing-masing app. Setiap app mendefinisikan koneksi database **per domain**:

```xml
<!-- apps/kependudukan/xml/dsnSource.prod.xml -->
<list>
    <!-- Database untuk bandung.kota2.web.id -->
    <dsn>
        <name>bandung.kota2.web.id</name>
        <host>db-server</host>
        <user>kependudukan</user>
        <pass>secretpass</pass>
        <db>kependudukan_bandung</db>
        <port>3306</port>
    </dsn>

    <!-- Database untuk bogor.kota2.web.id -->
    <dsn>
        <name>bogor.kota2.web.id</name>
        <host>db-server</host>
        <user>kependudukan</user>
        <pass>secretpass</pass>
        <db>kependudukan_bogor</db>
        <port>3306</port>
    </dsn>
</list>
```

**Mekanismenya sederhana:**

1. `$config->domain->attr['dsn']` diisi dari `$_SERVER["SERVER_NAME"]` (nama domain)
2. Model app memanggil `connectDB("bandung.kota2.web.id")`
3. `dsnSource.php` buka file `apps/{app}/xml/dsnSource.prod.xml`
4. Cari entry `<dsn>` yang `<name>`-nya cocok: `"bandung.kota2.web.id"`
5. Pakai kredensial dari entry itu untuk koneksi database

Jadi `<name>` di dsnSource **harus sama persis** dengan nama domain di `$_SERVER["SERVER_NAME"]`. Ini yang menghubungkan domain ke database yang tepat.

Dengan pola ini, **kode app sama persis** — yang berbeda hanya data di XML. App `kependudukan` tidak perlu tahu dia diakses dari domain mana; framework yang mengarahkan ke database yang tepat.

##### Ilustrasi: Satu Server, Tiga Domain, Beda Landing Page & Database

```
                    ┌─── bandung.kota2.web.id ──────────┐
                    │  Landing: subsidibbm               │
                    │  Level: kab │ ID Dagri: 3273       │
                    │  Apps: subsidibbm, gov2login       │
                    └────────────────────────────────────┘

                    ┌─── sumenep.kab.web.id ────────────┐
 Satu instance      │  Landing: sdi                      │
 phpVB di server ──▶│  Level: kab │ ID Dagri: 3529       │
                    │  Apps: sdi, gov2login              │
                    └────────────────────────────────────┘

                    ┌─── jabar.prov.web.id ─────────────┐
                    │  Landing: home                      │
                    │  Level: prov │ ID Dagri: 32         │
                    │  Apps: home, apbn, gov2login       │
                    └────────────────────────────────────┘
```

- **gov2login** — shared, dipakai semua domain
- **subsidibbm** — landing page Bandung, langsung ke layanan subsidi BBM
- **sdi** — landing page Sumenep, langsung ke Satu Data Indonesia
- **home** — landing page Jabar, portal umum
- Setiap domain langsung masuk ke app yang paling relevan untuk daerahnya
- Akses app lain tetap bisa via URL path (misal `/home` dari domain Bandung)

##### Stage Detection untuk Multi-Domain

phpVB mencari domain di semua `config.{stage}.xml`. Stage ditentukan dari **file config mana** yang memuat domain itu.

```
Request dari bandung.kota2.web.id:
  1. localhost? → bukan → skip
  2. Cari di XML → ditemukan di config.prod.xml → stage = "prod" ✓

Request dari ayam.gov2.web.id:
  1. localhost? → bukan → skip
  2. Cari di XML → ditemukan di config.dev.xml → stage = "dev" ✓

Request dari domain baru yang belum didaftarkan:
  1. localhost? → bukan → skip
  2. Cari di XML → tidak ditemukan → skip
  3. Fallback → stage = "dev" (aman, belum production-ready)
```

**Penting:** Domain yang ingin masuk production **harus** didaftarkan di `config.prod.xml`. Ini by design — memastikan tidak ada domain yang tidak sengaja masuk production.

#### Menambah Stage Baru

phpVB otomatis mengenali stage baru hanya dengan membuat file `config.{stage}.xml`. Contoh: buat `config.staging.xml`, daftarkan domain di dalamnya, dan phpVB langsung mengenali stage `staging` — tanpa mengubah kode deteksi.

Namun, **perilaku per-stage** (error reporting, display errors) ditentukan oleh switch statement di `core/config/index.php`. Saat ini hanya ada case eksplisit untuk `local`, `dev`, dan `prod`:

| Stage | `display_errors` | Error level |
|-------|-------------------|-------------|
| `local` | ON | Bisa diatur via `?error=all\|warning` |
| `dev` | ON | Bisa diatur via `?error=all\|warning` |
| `prod` | OFF | Notice & Warning disembunyikan |
| **Lainnya** | **ON** | **Sama seperti `dev` (default)** |

Stage baru yang belum punya case eksplisit (seperti `staging`) otomatis masuk ke **default yang berperilaku seperti `dev`** — error ditampilkan, aman untuk pengembangan. Ini by design: stage yang belum dikenali dianggap masih dalam tahap pengembangan, bukan production. Jika ingin perilaku berbeda, tambahkan case baru di switch statement `core/config/index.php`.

#### Config XML Structure

```xml
<!-- core/config/config.local.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<config>
    <secure>false</secure>
    <webroot>/</webroot>
    
    <domain>
        <localhost>home</localhost>
    </domain>
    
    <platform>
        <ssonode>http://sso.localhost</ssonode>
    </platform>
    
    <keycloak>
        <active>0</active>
        <!-- Keycloak OAuth2 URLs -->
    </keycloak>
</config>
```

### 3. Routing System (`core/init/route.php`)

#### URL Pattern

```
/{app}/{resource}/{cmd}/{scroll}/{id}
```

Contoh:
- `/home` → Home app index
- `/myapp/crud` → CRUD index
- `/myapp/crud/browse/1` → Browse page 1
- `/myapp/crud/read/123` → Read item 123

#### FastRoute Dispatcher

```php
// core/init/route.php
$dispatcher = FastRoute\simpleDispatcher(function($r) use ($routes) {
    foreach ($routes as $route) {
        $r->addRoute(
            $route->method,
            $route->uri,
            $route->handler
        );
    }
});

$routeInfo = $dispatcher->dispatch($httpMethod, $uri);
```

#### Route XML

```xml
<!-- apps/myapp/xml/route.xml -->
<route>
    <method>GET</method>
    <uri>/myapp/{cmd}[/{id}]</uri>
    <handler>myapp\model\index</handler>
</route>
```

### 4. MVC Pattern

#### Model Layer

Models extend base classes untuk mendapat fitur database dan utilities:

```php
<?php namespace App\myapp\model;

class crud extends \Gov2lib\crudModel {
    function __construct ($_dsn="") {
        global $config;
        $this->templateDir = __DIR__."/../view";
        $path = explode("\\", __CLASS__);
        $this->className = $path[sizeof($path)-1];
        $this->controller = __DIR__."/../".$this->className.".php";
        $this->tbl = new \stdClass();
        parent::__construct(trim($config->domain->attr['dsn']));
        $this->tbl->table = "my_table";
    }
}
```

**Model Hierarchy:**
```
\Exception
  └── Gov2lib\customException
        └── Gov2lib\document
              └── Gov2lib\dsnSource
                    ├── Gov2lib\crudModel (CRUD operations)
                    ├── Gov2lib\checkExist (file validation)
                    └── Gov2lib\gov2session (auth)
```

#### Controller Layer

Controllers handle request routing dan response:

```php
<?php namespace App\myapp;

class crud {
    function index () {
        global $self, $doc;
        $self->ses->authenticate('member');
        $doc->body("pageTitle", 'CRUD Page');
        $self->content();
    }

    function browse ($vars) {
        global $self, $doc;
        $data = $self->getRecords($vars['scroll']);
        return $doc->responseGet($data);
    }

    function add ($data) {
        global $self, $doc;
        $_id = $self->doAdd($data);
        return $doc->response("is-success", "refreshTable", $_id);
    }
}
```

#### View Layer (Twig Templates)

Templates menggunakan Twig dengan block system:

```twig
{# apps/myapp/view/body.html #}
{% extends "cubeLayout.html" %}

{% block content %}
    {% for item in contents %}
        {% include(item) %}
    {% endfor %}
{% endblock %}
```

### 5. Database Layer

#### DSN Configuration

```xml
<!-- apps/myapp/xml/dsnSource.local.xml -->
<list>
    <dsn>
        <name>master</name>
        <host>localhost</host>
        <user>db_user</user>
        <pass>db_password</pass>
        <db>database_name</db>
        <port>3306</port>
    </dsn>
</list>
```

#### MeekroDB Usage

```php
// Simple query
$results = \DB::query("SELECT * FROM %b WHERE id=%i", $table, $id);

// Insert
\DB::insert($table, ['nama' => 'Test', 'status' => 'active']);
$id = \DB::insertId();

// Update
\DB::update($table, ['nama' => 'Updated'], "id=%i", $id);

// Delete
\DB::delete($table, "id=%i", $id);
```

#### Table Configuration

```xml
<!-- apps/myapp/xml/dbTables.xml -->
<list>
    <table name="items">items</table>
    <table name="categories">categories</table>
</list>
```

Diakses sebagai:
```php
$this->tbl->items      // "items"
$this->tbl->categories // "categories"
```

### 6. Session & Authentication

#### JWT-Based Session

```php
// Create session
$self->ses->sesSave([
    'account_id' => 123,
    'fullname' => 'John Doe',
    'userRole' => 'member'
], $redirect = true);

// Read session
$self->ses->sesRead($_COOKIE['Gov2Session']);
$account_id = $self->ses->val['account_id'];

// Clear session
$self->ses->sesReset();
```

#### Authentication Levels

```php
// Require specific role or higher
$self->ses->authenticate('public');    // Anyone
$self->ses->authenticate('guest');     // Logged in
$self->ses->authenticate('member');    // Member+
$self->ses->authenticate('admin');     // Admin+
$self->ses->authenticate('webmaster'); // Webmaster only
```

#### Authorization

```php
// Check privilege for specific resource
$self->ses->authorize(
    $resource_id,    // Resource ID
    'wilayah',       // Resource table
    'member',        // Required role
    3                // Required level
);
```

### 7. Template System (Twig)

#### Theme Paths

Templates dicari dalam urutan:

1. `core/template/cube/` (default)
3. `core/template/general/`
4. `apps/{app}/view/` (app-specific, as `@{app}`)

#### Block Structure

```twig
{# Layout #}
<!DOCTYPE html>
<html>
<head>{% block head %}{% endblock %}</head>
<body>
    {% block header %}{% endblock %}
    {% block content %}{% endblock %}
    {% block footer %}{% endblock %}
    {% block js %}{% endblock %}
</body>
</html>
```

#### Template Variables

```php
// Set template variables
$doc->body("pageTitle", "My Page");
$doc->body("subTitle", "Subtitle");
$doc->vars(['var1' => 'value1', 'var2' => 'value2']);

// Register content templates
$self->content("main.html");
$self->content("sidebar.html", "left");
```

### 8. Vue.js Integration

#### PHP to Vue Data Binding

```php
// In model or controller
$GLOBALS['vueData']['records'] = [];
$GLOBALS['vueData']['geturl'] = '/myapp/crud';
$GLOBALS['vueData']['itemPerPage'] = 50;

$GLOBALS['vueCreated'] .= '
    eventBus.$on("refresh", this.loadData);
';

$GLOBALS['vueMethods'] .= '
    loadData: function() {
        axios.get(this.geturl).then(response => {
            this.records = response.data;
        });
    },
';
```

#### In Template

```html
<div id="app">
    <table>
        <tr v-for="item in records">
            <td>${ item.id }</td>
            <td>${ item.nama }</td>
        </tr>
    </table>
</div>

<script>
var app = new Vue({
    el: '#app',
    delimiters: ['${', '}'],
    data: {{ vueData|raw }},
    created: function() {
        {{ vueCreated|raw }}
    },
    methods: {
        {{ vueMethods|raw }}
    }
});
</script>
```

## Request Lifecycle

```
1. HTTP Request
   └→ public/index.php
       └→ session_start()
       └→ CORS headers
       └→ require core/init/index.php

2. Bootstrap (core/init/index.php)
   └→ Load config (environment detection)
   └→ Composer autoload (PSR-4)
   └→ $doc = new Gov2lib\document
   └→ Parse routes (core/init/route.php)
   └→ Initialize Twig (core/init/template.php)

3. Route Dispatch
   └→ FastRoute matches URI
   └→ Instantiate handler (model)
       └→ $self = new App\{app}\model\{class}
       └→ $self->ses = new Gov2lib\gov2session
       └→ $self->opt = new Gov2lib\gov2option
       └→ $self->sur = new Gov2lib\gov2survey
   └→ Instantiate controller
       └→ $controller = new App\{app}\{class}
   └→ Call method: $controller->$cmd($vars)

4. Controller Execution
   └→ Authenticate: $self->ses->authenticate('member')
   └→ Execute business logic
   └→ Prepare response

5. Response
   └→ Page request: $doc->render() via Twig
   └→ AJAX request: json_encode() output
```

## Key Design Patterns

### 1. Front Controller

Single entry point (`public/index.php`) menangani semua request.

### 2. Dependency Injection (v2.0.2)

Framework menyediakan DI Container untuk mengelola service lifecycle:

```php
// Modern: via DI Container
$app = Application::create();
$config = $app->make(ConfigInterface::class);
$router = $app->make(RouterInterface::class);

// Container supports auto-wiring
$container->bind(MyService::class, fn($c) => new MyService(
    $c->make(DatabaseInterface::class)
));

// Singleton services
$container->singleton(ConfigInterface::class, fn() => new AppConfig($dir, $server));
```

Legacy injection masih didukung:

```php
// Legacy: manual injection ke model
$self->ses = new Gov2lib\gov2session();
$self->opt = new Gov2lib\gov2option();
$self->sur = new Gov2lib\gov2survey();
```

### 3. Template Method

Base classes define template methods, subclasses implement:

```php
class crudModel extends dsnSource {
    function doAdd($data) { /* ... */ }
    function doRead($id) { /* ... */ }
    function doUpdate($data) { /* ... */ }
    function doDel($id) { /* ... */ }
}
```

### 4. Service Locator

Global `$doc` object provides access to framework services:

```php
global $doc;
$doc->body("key", "value");
$doc->response("is-success", "callback");
$doc->render();
```

### 5. Component-Based Architecture

Reusable components di `apps/components/`:

```php
$self->takeAll("components");  // Load all components
$self->take("components", "gov2nav", "setDefaultNav");
```

### 6. Configuration Over Code

XML configuration untuk:
- Routes (`route.xml`)
- Database credentials (`dsnSource.xml`)
- Table mappings (`dbTables.xml`)
- Menus (`menu.xml`)

### 7. Application Bootstrap (v2.0.2)

Central entry point yang mengelola seluruh lifecycle:

```php
// Modern bootstrap
$app = \Gov2lib\Application::create();
$app->boot();   // Register services, setup handlers, populate legacy globals
$app->run();    // Full request cycle: route → dispatch → handler → response

// Access container
$config = $app->make(\Gov2lib\Contracts\ConfigInterface::class);
$stage = $config->getStage(); // 'local', 'dev', 'prod'
```

### 8. HTTP Layer (v2.0.2)

Clean HTTP abstraction:

```php
// Request wraps superglobals
$request = \Gov2lib\Http\Request::createFromGlobals($webroot);
$request->input('nama');        // GET atau POST
$request->isAjax();            // true jika Accept: application/json
$request->pageId;              // readonly: extracted dari URI

// Response helpers
\Gov2lib\Http\Response::json(['data' => $results]);
\Gov2lib\Http\Response::success('is-success', 'refreshTable', $id);
\Gov2lib\Http\Response::error('Validation failed', 422);
\Gov2lib\Http\Response::redirect('/home');

// Router wraps FastRoute
$router = new \Gov2lib\Http\Router($webroot);
$router->loadRoutesFromXml('apps/myapp/xml/route.xml');
$result = $router->dispatch('GET', '/myapp/items');
// $result->status === RouteStatus::FOUND
// $result->handler, $result->controller, $result->vars
```

### 9. Interface Contracts (v2.0.2)

Setiap layer inti memiliki interface contract, memungkinkan penggantian implementasi:

```php
// ConfigInterface — bisa XML, .env, atau custom
$config->get('database.host');
$config->getStage();

// DatabaseInterface — implementasi nyata: MeekroAdapter (MySQL, v2.0.4)
// dan SupabaseAdapter (PostgREST, v2.0.5); dipilih per-app via tag
// <driver> di DSN XML — lihat 21-Data-Tiers
$db->query("SELECT * FROM users WHERE id = ?", [$id]);
$db->insert('users', ['nama' => 'John']);

// SessionInterface — bisa JWT cookie atau Supabase Auth
$session->isAuthenticated();
$session->getUserRole(); // returns UserRole enum

// RouterInterface — bisa FastRoute atau custom
$router->dispatch($request);
```

### 10. Typed Exceptions (v2.0.1)

Exception hierarchy yang terstruktur:

```php
// Semua extend HttpException
throw new \Gov2lib\Exceptions\AuthenticationException('Login diperlukan');  // 401
throw new \Gov2lib\Exceptions\AuthorizationException('Akses ditolak');     // 403
throw new \Gov2lib\Exceptions\NotFoundException('Data tidak ditemukan');    // 404
throw new \Gov2lib\Exceptions\ValidationException([                        // 422
    'email' => 'Email tidak valid'
]);

// ExceptionHandler otomatis convert ke response yang tepat
// AJAX → JSON error, Page → HTML error page
```

## Next Steps

- 📋 [MVC Guide](04-MVC-Guide) - Deep dive into MVC
- 🎨 [Templates](05-Templates) - Working with Twig
- 🗄️ [Database](06-Database) - Database operations
- 🔐 [Authentication](07-Authentication) - Auth & RBAC
- 🧩 [Components](08-Components) - Reusable components

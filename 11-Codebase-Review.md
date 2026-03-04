# phpVB Codebase Review

**Tanggal Review:** 28 Februari 2026
**Versi PHP Saat Ini:** 8.4
**Framework:** Custom MVC (Gov2lib) dengan DI Container & Interface Contracts (v5.0.2)
**Frontend:** Vue 2.4.4 + Bootstrap 4 + httpVueLoader (belum dimigrasi)
**Database:** MySQL/MariaDB via MeekroDB 2.5.1 + DatabaseInterface contract
**Template Engine:** Twig 3.20 + RendererInterface contract

---

## 1. Arsitektur Umum

phpVB menggunakan arsitektur **Component-Based MVC dengan DI Container & Interface Contracts** (v5.0.2). Alur request:

```
Browser Request
  -> public/index.php
    -> Application::create() → boot()
       • DI Container setup
       • Register core services (Config, Database, Session, Router, Renderer)
       • Load config (.env + XML)
       • Register ExceptionHandler
       • Populate legacy globals ($config, $doc, $publickey)
    -> Application::run()
       • Create Request from globals
       • Load routes (XML)
       • Router::dispatch() → RouteResult
       • Resolve handler via Container
       • Instantiate Controller
    -> Controller Execution
       • Authenticate user
       • Execute business logic
    -> Response
       • Page: Twig render() / Response::json()
```

### Struktur Direktori

```
phpVB/
├── public/              # Web root (index.php, .htaccess, static assets)
├── core/
│   ├── config/          # XML config per environment (local, dev, prod)
│   ├── init/            # Bootstrap: index.php, route.php, template.php
│   ├── lib/             # Library classes (Gov2lib namespace)
│   │   ├── Container/   # DI Container & ServiceProvider (v5.0.2)
│   │   ├── Contracts/   # Interface contracts (v5.0.2)
│   │   ├── Http/        # Request, Response, Router, ExceptionHandler (v5.0.2)
│   │   ├── Config/      # AppConfig, DatabaseConfig (v5.0.2)
│   │   ├── Enums/       # UserRole, UserStatus, HttpMethod, NotificationType (v5.0.1)
│   │   ├── Exceptions/  # Typed exceptions (v5.0.1)
│   │   ├── Application.php # Bootstrap singleton (v5.0.2)
│   │   └── ...          # 32+ legacy classes
│   ├── template/        # Twig templates (cube = default, general = fallback)
│   └── scripts/         # Vue build pipeline (webpack)
├── apps/
│   ├── home/            # Homepage module
│   ├── gov2login/       # Auth/SSO (paling kompleks, 26+ Vue components)
│   ├── gov2option/      # Konfigurasi/options
│   ├── gov2survey/      # Survey/kuesioner
│   ├── gov2pipe/        # Data pipeline/workflow
│   └── components/      # Shared Vue components (26 files)
├── vendor/              # Composer dependencies
├── composer.json
└── .env                 # Supabase keys, OpenAI keys
```

### Pola Modular per App

Setiap app mengikuti struktur konsisten:

```
apps/{appname}/
├── {appname}.php        # Controller/handler utama
├── model/               # Model classes (extends crudModel/crudHandler)
├── view/                # Twig HTML templates
├── vue/                 # Vue SFC components (.vue)
├── json/                # Konfigurasi form/fields
├── xml/                 # Route, DSN, table config, menu
└── sql/                 # Schema SQL
```

---

## 2. Backend PHP

### 2.1 Dependency (composer.json)

| Package | Versi | Fungsi |
|---------|-------|--------|
| nikic/fast-route | ^1.3 | URL routing |
| guzzlehttp/guzzle | ^7.8 | HTTP client (updated v5.0.1) |
| sergeytsalkov/meekrodb | 2.5.1 | Database ORM |
| league/oauth2-client | ^2.6 | OAuth2/KeyCloak SSO |
| mailgun/mailgun-php | ~1.7.2 | Email service |
| twig/twig | ^3.20 | Template engine |
| firebase/php-jwt | ^6.11 | JWT handling |
| vlucas/phpdotenv | ^5.6 | Environment variables (v5.0.2) |

### 2.2 Class Hierarchy

**Modern Architecture (v5.0.2+):**
```
Gov2lib\Application (Singleton bootstrap, DI Container)
Gov2lib\Container\Container (bind, singleton, make, auto-wiring)
Gov2lib\Container\ServiceProvider (abstract two-phase register+boot)
Gov2lib\Contracts\* (7 interfaces: Config, Database, Session, Router, Renderer, RouteResult, RouteStatus)
Gov2lib\Http\Request (wraps superglobals)
Gov2lib\Http\Response (static helpers: json, success, error, redirect)
Gov2lib\Http\Router (FastRoute wrapper with XML loading)
Gov2lib\Http\ExceptionHandler (global exception handler)
Gov2lib\Config\AppConfig (.env + XML, dot-notation)
Gov2lib\Config\DatabaseConfig (immutable value object)
Gov2lib\Enums\* (UserRole, UserStatus, HttpMethod, NotificationType)
Gov2lib\Exceptions\* (HttpException → Authentication, Authorization, NotFound, Validation, Config, Database)
```

**Legacy Hierarchy (masih aktif, backward compatible):**
```
Gov2lib\customException
  └── Gov2lib\document (Twig rendering, body data, error pages)
       └── Gov2lib\dsnSource (DB connection via XML DSN)
            └── Gov2lib\checkExist (validation helpers)
                 └── Gov2lib\crudModel (doAdd, doUpdate, doDel, doRead, doBrowse)
                      └── Gov2lib\crudHandler (HTTP request mapping)
                           └── App\{app}\model\{class} (app-specific logic)
```

### 2.3 Pola yang Perlu Diperhatikan

**Kekuatan:**
- Namespace PSR-4 sudah diterapkan (`Gov2lib\`, `App\`)
- MeekroDB menggunakan parameterized queries (`%i`, `%s`) -- aman dari SQL injection
- JWT session management sudah ada (firebase/php-jwt)
- Multi-environment config via XML (local, dev, prod) + `.env` support (v5.0.2)
- Modular per-app architecture
- **DI Container dengan auto-wiring** (v5.0.2) -- mengurangi coupling
- **Interface Contracts** (v5.0.2) -- clean architecture boundaries untuk Config, Database, Session, Router, Renderer
- **Typed Exceptions** (v5.0.1) -- AuthenticationException, AuthorizationException, ValidationException, dll
- **PHP Enums** (v5.0.1) -- UserRole, UserStatus, HttpMethod, NotificationType
- **HTTP Layer** (v5.0.2) -- Request, Response, Router, ExceptionHandler
- **Config system modern** (v5.0.2) -- AppConfig (.env + XML), DatabaseConfig (immutable VO)
- **Guzzle 7.8+** (v5.0.1) -- upgraded dari versi 6
- **Testing & quality tools** (v5.0.1) -- PHPUnit, PHPStan, PHP-CS-Fixer

**Kelemahan yang Masih Ada (Legacy Code):**

1. **Type hints belum lengkap di legacy code** -- Class baru sudah typed, tapi legacy masih banyak tanpa type:
   ```php
   // Saat ini (tanpa type hint)
   function doBrowseTags ($source_id,...) { ... }

   // Seharusnya (PHP 8.4)
   function doBrowseTags(int $source_id, ...): array { ... }
   ```

2. **Penggunaan `global` keyword di legacy code** -- DI Container sudah ada, tapi legacy code masih pakai `global $self, $doc, $config`. Application::boot() populate legacy globals untuk backward compatibility.

3. **Variable variables di legacy** -- Masih ada di `gov2session.php` (`${"_".$_level1."_id"}`), perlu direfactor ke array/object.

4. **Visibility modifier tidak konsisten di legacy** -- Class baru (v5.0.2) sudah konsisten, tapi legacy classes masih banyak tanpa explicit public/private/protected.

5. ~~**Error handling custom** dengan format string~~ -- **RESOLVED di v5.0.1** dengan typed exceptions (`AuthenticationException`, `AuthorizationException`, dll). Legacy format `"Code:Message"` masih didukung.

6. ~~**Guzzle versi 6**~~ -- **RESOLVED di v5.0.1**, upgraded ke Guzzle ^7.8.

7. **Tidak ada migration system** -- Schema SQL manual tanpa versioning.

---

## 3. Frontend Vue.js + Bootstrap

### 3.1 Stack Saat Ini

| Komponen | Versi | Status |
|----------|-------|--------|
| Vue.js | 2.4.4 (CDN: 2.6.11) | EOL sejak 31 Dec 2023 |
| Webpack | 3.6.0 | Legacy (current: 5.x) |
| Babel | 6.26.0 | Legacy (current: 7.x) |
| Bootstrap | 4.x | Maintenance mode |
| Bootstrap-Vue | Latest (untuk BS4) | EOL dengan Vue 2 |
| jQuery | Included | Redundant dengan Vue |

### 3.2 Component Loading: httpVueLoader

Aplikasi menggunakan **httpVueLoader** -- memuat `.vue` files via HTTP request saat runtime, bukan webpack bundle:

```javascript
// (legacy, sudah dihapus — sekarang di core/template/cube/cubeJS.html)
new Vue({
    el: '#app',
    components: {
        {% for component in components %}
            '{{ item.tag }}': httpVueLoader('{{ webroot }}/{{ item.pageID }}/vue/{{ item.component }}'),
        {% endfor %}
    }
});
```

Kelebihan: development cepat tanpa rebuild. Kekurangan: performa buruk di production (setiap component = 1 HTTP request).

### 3.3 State Management: Event Bus

Tidak ada Vuex/Pinia. Komunikasi antar-component via global event bus:

```javascript
const eventBus = new Vue(); // global instance

// Emit
eventBus.$emit('openNotif', data);
eventBus.$emit('refreshData' + this.instance);

// Listen
eventBus.$on('openNotif', this.openNotif);
```

Events yang digunakan: `openNotif`, `refreshData`, `changepage`, `searchQuery`, `progressBar`, `loadingStart`, `loadingDone`, dan lainnya.

### 3.4 API Communication

Axios digunakan untuk komunikasi ke backend PHP:

```javascript
// public/js/gov2form.js -- Form class
axios[requestType](url, this.data(), { withCredentials: true })
    .then(response => { this.onSuccess(response.data); })
    .catch(error => { this.onFail(error.response.data); });
```

### 3.5 Gap yang Ditemukan

- Tidak ada TypeScript
- Tidak ada Composition API (Options API only)
- Tidak ada code splitting/lazy loading
- Tidak ada unit testing framework
- jQuery masih dimuat bersamaan Vue
- Tidak ada tree-shaking (Webpack 3)
- iFrame masih digunakan untuk beberapa fitur

---

## 4. Database Layer

### 4.1 Koneksi: Dual Pattern

Dua mekanisme koneksi hidup bersamaan:

1. **dsnSource.php (Legacy)** -- Raw `mysqli_connect()` + konfigurasi via `\DB::$host`, `\DB::$user`
2. **DBConnector.php (Modern)** -- Instance `new \MeekroDB(...)`

### 4.2 Konfigurasi DSN (XML)

```xml
<!-- apps/home/xml/dsnSource.local.xml -->
<dsn>
  <name>gov2core.local</name>
  <host>localhost</host>
  <user>root</user>
  <pass>Kn3+@zXIg2R26j</pass>
  <db>gov2core</db>
</dsn>
```

Mendukung multi-environment: `dsnSource.local.xml`, `dsnSource.dev.xml`, `dsnSource.siap.xml`.

### 4.3 Operasi CRUD (crudModel.php)

```php
// CREATE
\DB::insert($this->tbl->table, $_fields);
$_id = \DB::insertId();

// READ
$result = \DB::queryFirstRow("SELECT * FROM %b WHERE id=%i", $table, $id);

// UPDATE
\DB::update($this->tbl->table, $_fields, "id=%i", $id);

// DELETE
\DB::delete($this->tbl->table, "id=%i", $id);

// BROWSE (paginated)
$results = \DB::query("SELECT * FROM %b WHERE parent_id=%i LIMIT %i,%i",
    $table, $parent_id, $offset, $limit);
```

### 4.4 Schema SQL

Schema yang ditemukan:

- **member** -- 13 kolom, composite PK (id, kab_id), ENUM untuk status/role
- **privilege** -- Hierarchical geographic data (provinsi/kabupaten/kecamatan/kelurahan)
- **daftar_aset** -- Asset listing sederhana
- **opd** -- Reference data organizational units

Karakteristik: campuran MyISAM/InnoDB, charset inconsistent (latin1/utf8), ENUM banyak digunakan, tidak ada foreign key constraints.

### 4.5 Temuan Kritis

- **Tidak ada migration system** -- Schema changes manual
- **Tidak ada stored procedures/views/triggers** -- Semua logic di PHP
- **Credentials plain text di XML** (mitigasi: `.env` support di v5.0.2)
- **Tidak ada connection pooling**
- **Transaction** hanya di survey module (`\DB::startTransaction()`)
- **Dynamic table names via string interpolation** (aman karena dari XML config, tapi pattern berisiko)

---

## 5. Supabase Integration

### Status Saat Ini

`.env` sudah berisi credentials Supabase:

```
SUPABASE_URL=https://jfkwrygskojcqkqopihh.supabase.co
SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...
```

Namun **tidak ada kode yang menggunakan Supabase** di seluruh codebase. Credentials ini kemungkinan disiapkan untuk integrasi masa depan.

---

## 6. PWA Readiness

### Status: Tidak Ada Implementasi PWA

- Tidak ada `manifest.json`
- Tidak ada service worker
- Tidak ada offline caching strategy
- Tidak ada meta tags PWA di HTML templates
- HTTPS enforcement tidak dikonfigurasi di level aplikasi

---

## 7. Template & Theming

### Template System

```
core/template/
├── cube/         # Template "cube" (default, Bootstrap 5)
└── general/      # Fallback templates
```

> **Catatan:** Template lama (bootstrap, bulma, krisna) sudah dihapus. Semua template baru berbasis Bootstrap 5 dan dinamai sesuai nama template.

Template "cube" adalah template default dengan layout responsive, sidebar, navbar, dan integrasi Vue.

### Pola Template (Twig + Vue)

Server-side rendering via Twig menghasilkan HTML dengan placeholder Vue:

```html
<div id="app">
  <header>{% block header %}{% endblock %}</header>
  <div id="page-wrapper">
    <div id="nav-col">{% block sidebar %}{% endblock %}</div>
    <div id="content-wrapper">{% block content %}{% endblock %}</div>
  </div>
</div>
```

Vue kemudian "menghidupkan" komponen di client-side.

---

## 8. Ringkasan Skor Review

| Area | Skor (v5.0.0) | Skor (v5.0.2) | Catatan v5.0.2 |
|------|----------------|----------------|----------------|
| Arsitektur | 6/10 | **8/10** | DI Container, Interface Contracts, clean HTTP layer |
| PHP Code Quality | 5/10 | **7/10** | Enums, typed exceptions, helper functions; legacy code masih perlu refactor |
| Frontend | 4/10 | 4/10 | Vue 2 EOL, belum dimigrasi (Fase 3) |
| Database | 5/10 | **7/10** | DatabaseInterface contract, DatabaseConfig VO, .env support |
| Security | 6/10 | **7/10** | Typed auth exceptions, .env menggantikan credentials di XML |
| Testability | 2/10 | **5/10** | PHPUnit + PHPStan + PHP-CS-Fixer tersedia, DI memudahkan mocking |
| PWA Readiness | 0/10 | 0/10 | Belum ada implementasi (Fase 6) |
| Supabase Integration | 1/10 | 1/10 | Hanya credentials, belum ada implementasi (Fase 4) |
| Documentation | 3/10 | **6/10** | Wiki lengkap, inline docs bertambah di class baru |
| Maintainability | 4/10 | **6/10** | Interface-based design, composer scripts, structured exceptions |

**Skor Keseluruhan: 3.6/10 → 5.1/10** -- Peningkatan signifikan di arsitektur backend. Frontend dan PWA masih membutuhkan migrasi (Fase 3-6).

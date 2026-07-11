# 18. API Reference

Referensi lengkap class library, built-in applications, konfigurasi, dan dependencies phpVB Framework.

## Core Library Classes (v2.0.2)

### Architecture

| Class | Deskripsi |
|-------|-----------|
| `Gov2lib\Application` | Bootstrap class, DI setup, request cycle |
| `Gov2lib\Container\Container` | DI container (bind, singleton, auto-wiring) |
| `Gov2lib\Container\ServiceProvider` | Abstract two-phase service provider |

### Contracts / Interfaces

| Interface | Deskripsi |
|-----------|-----------|
| `Gov2lib\Contracts\ConfigInterface` | Configuration abstraction |
| `Gov2lib\Contracts\DatabaseInterface` | Database abstraction |
| `Gov2lib\Contracts\SessionInterface` | Session/auth abstraction |
| `Gov2lib\Contracts\RouterInterface` | Routing abstraction |
| `Gov2lib\Contracts\RendererInterface` | Template rendering abstraction |
| `Gov2lib\Contracts\RouteResult` | Immutable route dispatch result |
| `Gov2lib\Contracts\RouteStatus` | Enum: FOUND, NOT_FOUND, METHOD_NOT_ALLOWED |
| `Gov2lib\Contracts\CrudRepositoryInterface` | CRUD row-level lintas-tier (v2.0.4) — add/read/update/delete/browse/count/columns |

### Database Adapters (v2.0.4–v2.0.6)

| Class | Deskripsi |
|-------|-----------|
| `Gov2lib\Database\MeekroAdapter` | `DatabaseInterface` di atas facade `\DB::` (MySQL, tier 2) |
| `Gov2lib\Database\SupabaseAdapter` | `DatabaseInterface` di atas PostgREST/Guzzle (tier 3) |
| `Gov2lib\Database\MeekroCrudRepository` | Repository row-level MySQL |
| `Gov2lib\Database\SupabaseCrudRepository` | Repository row-level Supabase |
| `Gov2lib\fileSource` | Datasource file lokal path-safe (tier 1, v2.0.3) |

Akses via `dsnSource::db()` / `dsnSource::repo()`; driver per-app dari tag `<driver>` DSN XML — lihat [21-Data-Tiers](21-Data-Tiers).

### HTTP Layer

| Class | Deskripsi |
|-------|-----------|
| `Gov2lib\Http\Request` | HTTP request wrapper (input, query, post, headers) |
| `Gov2lib\Http\Response` | Static response helpers (json, success, error, redirect) |
| `Gov2lib\Http\Router` | FastRoute wrapper with XML loading & legacy support |
| `Gov2lib\Http\ExceptionHandler` | Global exception/error handler |

### Config System

| Class | Deskripsi |
|-------|-----------|
| `Gov2lib\Config\AppConfig` | Modern config (.env + XML, dot-notation) |
| `Gov2lib\Config\DatabaseConfig` | Immutable DB config value object |

### Enums

| Enum | Values |
|------|--------|
| `Gov2lib\Enums\UserRole` | PUBLIC, GUEST, MEMBER, ADMIN, WEBMASTER, OWNER |
| `Gov2lib\Enums\UserStatus` | ACTIVE, PENDING, SUSPENDED, INACTIVE |
| `Gov2lib\Enums\HttpMethod` | GET, POST, PUT, PATCH, DELETE, OPTIONS |
| `Gov2lib\Enums\NotificationType` | PRIMARY, INFO, SUCCESS, WARNING, DANGER |

### Typed Exceptions

| Exception | HTTP Status |
|-----------|-------------|
| `Gov2lib\Exceptions\HttpException` | Base HTTP exception |
| `Gov2lib\Exceptions\AuthenticationException` | 401 |
| `Gov2lib\Exceptions\AuthorizationException` | 403 |
| `Gov2lib\Exceptions\NotFoundException` | 404 |
| `Gov2lib\Exceptions\ValidationException` | 422 (with field errors) |
| `Gov2lib\Exceptions\ConfigException` | 500 |
| `Gov2lib\Exceptions\DatabaseException` | 500 |
| `Gov2lib\Exceptions\SupabaseException` | 500 — simpan `httpStatus` + `pgCode` PostgREST (v2.0.5) |
| `Gov2lib\Exceptions\UnsupportedDriverOperationException` | 500 — operasi tak tersedia di driver aktif (v2.0.5) |

### Helper Functions

| Fungsi | Deskripsi |
|--------|-----------|
| `app()` | Get Application singleton |
| `env()` | Get environment variable with type casting |
| `cint()` | Safe integer conversion |
| `safe_string()` | Safe string conversion |

### Legacy Base Classes

| Class | Deskripsi |
|-------|-----------|
| `Gov2lib\customException` | Exception handling (legacy) |
| `Gov2lib\document` | Page management |
| `Gov2lib\dsnSource` | Database connection |
| `Gov2lib\crudModel` | CRUD operations |
| `Gov2lib\checkExist` | File validation |

### Service Classes

| Class | Deskripsi |
|-------|-----------|
| `Gov2lib\gov2session` | Session & auth |
| `Gov2lib\gov2option` | Options API |
| `Gov2lib\gov2survey` | Survey API |
| `Gov2lib\api` | REST API client |
| `Gov2lib\DBConnector` | Temporary DB connection |

### Handler Classes

| Class | Deskripsi |
|-------|-----------|
| `Gov2lib\loginHandler` | Login routes |
| `Gov2lib\roleHandler` | Role management |
| `Gov2lib\privilegeHandler` | Privilege management |
| `Gov2lib\optionsHandler` | Options page |
| `Gov2lib\surveyHandler` | Survey page |

### Utility Classes

| Class | Deskripsi |
|-------|-----------|
| `Gov2lib\js` | JavaScript serving |
| `Gov2lib\css` | CSS serving |
| `Gov2lib\XLSXWriter` | Excel export |
| `Gov2lib\eSignClient` | E-signature |

---

## Built-in Applications

| App | Deskripsi |
|-----|-----------|
| `home` | Default home/dashboard |
| `gov2login` | Authentication & user management |
| `gov2option` | Options/services management |
| `gov2survey` | Survey/questionnaire module |
| `gov2pipe` | Data pipeline |
| `components` | Reusable UI components (7) |
| `examples` | Example applications |

---

## Configuration Files

### Core Config

| File | Deskripsi |
|------|-----------|
| `core/config/index.php` | Stage detection, error reporting |
| `core/config/config.*.xml` | Per-stage configuration |
| `core/config/route.xml` | Global routes |
| `core/config/menu.*.xml` | Navigation menus |
| `core/config/shift.xml` | Time-based access |

### App Config

| File | Deskripsi |
|------|-----------|
| `apps/{app}/xml/route.xml` | App routes |
| `apps/{app}/xml/dbTables.xml` | Table mappings |
| `apps/{app}/xml/dsnSource.*.xml` | Database credentials (gitignored) |
| `apps/{app}/xml/menu.xml` | App menu |
| `apps/{app}/xml/superuser.xml` | Superuser definitions (opsional) |
| `apps/{app}/json/*.json` | Field schemas |

---

## Template Themes

| Theme | Deskripsi |
|-------|-----------|
| `cube/` | Template default (Bootstrap 5) |
| `general/` | Fallback templates |

> Template lama (bulma, bootstrap, krisna) sudah dihapus. Semua template baru berbasis Bootstrap 5 dan dinamai sesuai nama template, bukan nama CSS framework.

---

## Dependencies

### Runtime

| Package | Versi | Deskripsi |
|---------|-------|-----------|
| nikic/fast-route | ^1.3 | URL routing |
| twig/twig | ^3.20 | Template engine |
| sergeytsalkov/meekrodb | 2.5.1 | Database ORM |
| guzzlehttp/guzzle | ^7.8 | HTTP client |
| firebase/php-jwt | ^6.11 | JWT tokens |
| league/oauth2-client | ^2.6 | OAuth2 |
| vlucas/phpdotenv | ^5.6 | Environment variables |
| league/commonmark | ^2.6 | Markdown renderer (GFM) |
| mailgun/mailgun-php | ~1.7.2 | Email |
| asimlqt/php-google-spreadsheet-client | 3.0.* | Google Sheets |

### Development

| Package | Versi | Deskripsi |
|---------|-------|-----------|
| phpunit/phpunit | ^11.0 | Unit testing |
| phpstan/phpstan | ^2.0 | Static analysis |
| friendsofphp/php-cs-fixer | ^3.0 | Code style |
| squizlabs/php_codesniffer | ^3.9 | Code quality |
| phpcompatibility/php-compatibility | ^9.3 | Compatibility |

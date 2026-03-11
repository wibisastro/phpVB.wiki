# phpVB Framework Documentation

Complete documentation for phpVB (PHP Vue Bulma/Bootstrap) Framework — framework web hybrid untuk aplikasi pemerintahan Indonesia. Arsitektur hybrid: PHP+Twig merender layout server-side, Vue.js merender konten interaktif client-side.

## Getting Started

### [01. Home](Home)
Filosofi hybrid rendering, tujuan framework, fitur utama, dan overview.

### [02. Quick Start](02-Quick-Start)
Installation guide and creating your first application.
- Installation & prerequisites
- Database setup
- Creating first app
- Creating CRUD app
- Common issues

### [03. Architecture](03-Architecture)
Framework architecture and core components.
- Directory structure
- Request lifecycle
- Core components
- Design patterns

## Core Concepts

### [04. MVC Guide](04-MVC-Guide)
Model-View-Controller implementation.
- Models (document, dsnSource, crudModel)
- Controllers (page, AJAX, API)
- Views (Twig templates)
- Database operations
- CRUD patterns

### [05. Templates](05-Templates)
Working with Twig templates.
- Template structure
- Template inheritance
- Twig syntax
- Vue.js integration
- Template patterns

### [06. Database](06-Database)
Database operations with MeekroDB.
- Configuration (DSN, tables)
- MeekroDB usage
- CRUD operations
- Hierarchical data
- Validation
- Best practices

### [07. Authentication](07-Authentication)
Authentication and authorization system.
- Session management (JWT)
- Authentication levels
- Authorization
- Superuser system
- SSO integration
- OAuth2/Keycloak
- Member management
- API authentication

### [08. Components](08-Components)
Reusable UI components.
- Built-in components (7 components)
- Loading components
- gov2nav (Navigation)
- gov2notification (Alerts)
- gov2search (Search)
- gov2table (Data table)
- gov2pagination (Pagination)
- gov2formfield (Form fields)
- gov2button (Buttons)
- Creating custom components
- Component communication

## Setup & Operations

### [10. Setup Guide](10-Setup-Guide)
Panduan instalasi dan konfigurasi environment.
- Windows (Laragon/XAMPP/WAMP)
- Linux Ubuntu (Apache)
- Environment configuration
- Troubleshooting setup

## Troubleshooting

### [09. Troubleshooting](09-Troubleshooting)
Common issues and solutions.
- Installation issues
- Routing issues
- Database issues
- Authentication issues
- Template issues
- Vue.js issues
- Performance issues
- Error logging
- Debug mode
- Getting help

### [14. Options (Pengaturan)](14-Options)
Fitur penyimpanan konfigurasi per-aplikasi.
- Konsep Options & Services
- Hierarki cluster + option item
- Panel Pengaturan di sidebar (offcanvas)
- Setup & View workflow
- Database schema & routing
- Menambahkan Options ke app baru

### [15. Pageroles](15-Pageroles)
Sistem kontrol akses halaman berbasis role.
- Cara kerja & alur autentikasi
- Format pageroles.xml per app
- Prioritas loading (app-specific vs global)
- Perbedaan level antar app
- Hubungan dengan UserRole Enum
- API endpoint getPageroles

### [16. Unit Kerja](16-UnitKerja)
Fitur pemilihan unit organisasi di side panel.
- Side panel offcanvas multi-purpose
- Tree drilldown + search + lock by role
- API endpoints & session management
- Database schema (tabel organisasi)
- Error handling & topbar indicator

### [17. Login, Profile & Logout](17-Login-Profile-Logout)
Routing login/profile/logout yang ditumpangkan pada app aktif.
- Konsep security by obscurity (hidden controllers)
- Alur redirect login ↔ profile
- Route configuration & bagaimana routing bekerja
- Template namespace (@gov2login/ prefix)
- Checklist implementasi

### [18. Layout Guide](18-Layout-Guide)
Dokumentasi lengkap layout Cube theme — semua area, Twig block, dan komponen.
- Head (CSS, JS, fonts), Sidebar (menu, toggle, pin, treeview)
- Header/topbar (visual layout desktop, mobile, guest + semua komponen)
- Content area (notification, pagetitle, content), Footer
- Side panel offcanvas, Vue instance & component registration
- Twig block summary, CSS class reference, script loading order
- Side panel triggers & file terkait

### [19. Error Pages](19-Error-Pages)
Halaman error Cube theme — 404, route not found, dan error handling.
- Jenis error dan template mapping
- error404 (app tidak ada) vs errorRouteNotFound (route salah)
- Flow error handling (exception → template selection)
- README sebagai landing page per app
- Cara membuat error page baru

## Refactoring & Release

### [11. Codebase Review](11-Codebase-Review)
Review arsitektur dan analisis teknis codebase.

### [12. Refactoring Plan](12-Refactoring-Plan)
Rencana refactoring 7 fase — modernisasi dalam arsitektur hybrid (Twig dipertahankan, Vue 3 upgrade, BS5, PWA ringan).

### [13. Release Notes](13-Release-Notes)
Catatan perubahan per versi.

## Framework Reference

### Core Library Classes (v5.0.2)

**Architecture (baru di v5.0.2):**
- `Gov2lib\Application` - Bootstrap class, DI setup, request cycle
- `Gov2lib\Container\Container` - DI container (bind, singleton, auto-wiring)
- `Gov2lib\Container\ServiceProvider` - Abstract two-phase service provider

**Contracts / Interfaces (baru di v5.0.2):**
- `Gov2lib\Contracts\ConfigInterface` - Configuration abstraction
- `Gov2lib\Contracts\DatabaseInterface` - Database abstraction
- `Gov2lib\Contracts\SessionInterface` - Session/auth abstraction
- `Gov2lib\Contracts\RouterInterface` - Routing abstraction
- `Gov2lib\Contracts\RendererInterface` - Template rendering abstraction
- `Gov2lib\Contracts\RouteResult` - Immutable route dispatch result
- `Gov2lib\Contracts\RouteStatus` - Enum: FOUND, NOT_FOUND, METHOD_NOT_ALLOWED

**HTTP Layer (baru di v5.0.2):**
- `Gov2lib\Http\Request` - HTTP request wrapper (input, query, post, headers)
- `Gov2lib\Http\Response` - Static response helpers (json, success, error, redirect)
- `Gov2lib\Http\Router` - FastRoute wrapper with XML loading & legacy support
- `Gov2lib\Http\ExceptionHandler` - Global exception/error handler

**Config System (baru di v5.0.2):**
- `Gov2lib\Config\AppConfig` - Modern config (.env + XML, dot-notation)
- `Gov2lib\Config\DatabaseConfig` - Immutable DB config value object

**Enums (baru di v5.0.1):**
- `Gov2lib\Enums\UserRole` - PUBLIC, GUEST, MEMBER, ADMIN, WEBMASTER, OWNER
- `Gov2lib\Enums\UserStatus` - ACTIVE, PENDING, SUSPENDED, INACTIVE
- `Gov2lib\Enums\HttpMethod` - GET, POST, PUT, PATCH, DELETE, OPTIONS
- `Gov2lib\Enums\NotificationType` - PRIMARY, INFO, SUCCESS, WARNING, DANGER

**Typed Exceptions (baru di v5.0.1):**
- `Gov2lib\Exceptions\HttpException` - Base HTTP exception
- `Gov2lib\Exceptions\AuthenticationException` - 401
- `Gov2lib\Exceptions\AuthorizationException` - 403
- `Gov2lib\Exceptions\NotFoundException` - 404
- `Gov2lib\Exceptions\ValidationException` - 422 (with field errors)
- `Gov2lib\Exceptions\ConfigException` - 500
- `Gov2lib\Exceptions\DatabaseException` - 500

**Helper Functions (baru di v5.0.1):**
- `app()` - Get Application singleton
- `env()` - Get environment variable with type casting
- `cint()` - Safe integer conversion
- `safe_string()` - Safe string conversion

**Legacy Base Classes:**
- `Gov2lib\customException` - Exception handling (legacy)
- `Gov2lib\document` - Page management
- `Gov2lib\dsnSource` - Database connection
- `Gov2lib\crudModel` - CRUD operations
- `Gov2lib\checkExist` - File validation

**Service Classes:**
- `Gov2lib\gov2session` - Session & auth
- `Gov2lib\gov2option` - Options API
- `Gov2lib\gov2survey` - Survey API
- `Gov2lib\api` - REST API client
- `Gov2lib\DBConnector` - Temporary DB connection

**Handler Classes:**
- `Gov2lib\loginHandler` - Login routes
- `Gov2lib\roleHandler` - Role management
- `Gov2lib\privilegeHandler` - Privilege management
- `Gov2lib\optionsHandler` - Options page
- `Gov2lib\surveyHandler` - Survey page

**Utility Classes:**
- `Gov2lib\js` - JavaScript serving
- `Gov2lib\css` - CSS serving
- `Gov2lib\XLSXWriter` - Excel export
- `Gov2lib\eSignClient` - E-signature

### Built-in Applications

**Core Apps:**
- `home` - Default home/dashboard
- `gov2login` - Authentication & user management
- `gov2option` - Options/services management
- `gov2survey` - Survey/questionnaire module
- `gov2pipe` - Data pipeline
- `components` - Reusable UI components (7)
- `examples` - Example applications

### Configuration Files

**Core Config:**
- `core/config/index.php` - Stage detection, error reporting
- `core/config/config.*.xml` - Per-stage configuration
- `core/config/route.xml` - Global routes
- `core/config/menu.*.xml` - Navigation menus
- `core/config/shift.xml` - Time-based access

**App Config:**
- `apps/{app}/xml/route.xml` - App routes
- `apps/{app}/xml/dbTables.xml` - Table mappings
- `apps/{app}/xml/dsnSource.*.xml` - Database credentials
- `apps/{app}/xml/menu.xml` - App menu
- `apps/{app}/xml/superuser.xml` - Superuser definitions
- `apps/{app}/json/*.json` - Field schemas

### Template Themes

**Available Themes:**
- `cube/` - Template "cube" (default, Bootstrap 5)
- `general/` - Fallback templates

> **Catatan:** Template lama (bulma, bootstrap, krisna) sudah dihapus. Semua template baru berbasis Bootstrap 5 dan dinamai sesuai nama template, bukan nama CSS framework.

### Dependencies

**Runtime:**
- nikic/fast-route ^1.3 - URL routing
- twig/twig ^3.20 - Template engine
- sergeytsalkov/meekrodb 2.5.1 - Database ORM
- guzzlehttp/guzzle ^7.8 - HTTP client
- firebase/php-jwt ^6.11 - JWT tokens
- league/oauth2-client ^2.6 - OAuth2
- vlucas/phpdotenv ^5.6 - Environment variable management
- mailgun/mailgun-php ~1.7.2 - Email
- asimlqt/php-google-spreadsheet-client 3.0.* - Google Sheets

**Development:**
- phpunit/phpunit ^11.0 - Unit testing
- phpstan/phpstan ^2.0 - Static analysis
- friendsofphp/php-cs-fixer ^3.0 - Code style
- squizlabs/php_codesniffer ^3.9 - Code quality
- phpcompatibility/php-compatibility ^9.3 - Compatibility

## Quick Reference

### Common Patterns

#### Creating New App
```bash
mkdir -p apps/myapp/{model,view,xml,json,vue}
```

#### Model Template
```php
<?php namespace App\myapp\model;

class index extends \Gov2lib\crudModel {
    function __construct () {
        global $config;
        $this->templateDir = __DIR__."/../view";
        $path = explode("\\", __CLASS__);
        $this->className = $path[sizeof($path)-1];
        $this->controller = __DIR__."/../".$this->className.".php";
        $this->tbl = new \stdClass();
        parent::__construct(trim($config->domain->attr['dsn']));
        $this->tbl->table = "table_name";
    }
}
```

#### Controller Template
```php
<?php namespace App\myapp;

class index {
    function __construct () {
        global $self;
        $self->takeAll("components");
    }

    function index () {
        global $self, $doc;
        $self->ses->authenticate('member');
        $doc->body("pageTitle", 'Page Title');
        $self->content();
    }
}
```

#### Route Template
```xml
<route>
    <method>GET</method>
    <uri>/myapp/{cmd}[/{id}]</uri>
    <handler>myapp\model\index</handler>
</route>
```

### Database Operations

```php
// Select
$results = DB::query("SELECT * FROM %b WHERE status=%s", $table, 'active');

// Insert
DB::insert($table, ['nama' => 'Test', 'status' => 'active']);
$id = DB::insertId();

// Update
DB::update($table, ['status' => 'inactive'], "id=%i", $id);

// Delete
DB::delete($table, "id=%i", $id);

// CRUD methods
$id = $self->doAdd($data);
$record = $self->doRead($id);
$self->doUpdate($data);
$self->doDel($id);
```

### Authentication

```php
// Authenticate user
$self->ses->authenticate('member');

// Authorize resource access
$self->ses->authorize($resource_id, 'table', 'role', $level);

// Session data
$account_id = $self->ses->val['account_id'];
$role = $self->ses->val['userRole'];
```

### Template Variables

```php
// Set variables
$doc->body("pageTitle", "My Page");
$doc->vars(['var1' => 'val1', 'var2' => 'val2']);

// Load components
$self->takeAll("components");
$self->take("components", "gov2nav", "setDefaultNav");
```

```twig
{# Use variables #}
{{ pageTitle }}
{{ var1 }}

{# Include components #}
{% include('@components/gov2nav.html') %}
{% include('@components/gov2table.html') %}
```

### Responses

```php
// Success response
return $doc->response("is-success", "refreshTable", $id);

// Error response
return $doc->response("is-danger", "showError");

// Data response
return $doc->responseGet($data);

// Auth error response
return $doc->responseAuth(['error' => 'Unauthorized']);
```

## Command Reference

### Installation
```bash
# Install dependencies
composer install

# Update dependencies
composer update

# Check dependencies
composer show
```

### Database
```bash
# Connect to MySQL
mysql -u user -p database

# Import schema
mysql -u user -p database < schema.sql

# Export database
mysqldump -u user -p database > backup.sql
```

### Apache
```bash
# Enable mod_rewrite
sudo a2enmod rewrite

# Restart Apache
sudo systemctl restart apache2

# Check configuration
apache2ctl -t

# View error log
tail -f /var/log/apache2/error.log
```

### File Permissions
```bash
# Set permissions
chmod -R 755 public/
chmod -R 775 apps/

# Set ownership
chown -R www-data:www-data /path/to/phpVB
```

## Version Information

- **Framework:** phpVB 5.0.2
- **PHP Required:** 8.4+
- **Database:** MySQL 5.7+ / MariaDB 10.3+
- **Web Server:** Apache 2.4+ with mod_rewrite
- **Author:** Wibisono Sastrodiwiryo
- **Organization:** eGov Lab UI / Cyber Gov Labs
- **License:** Copyleft (eGov Lab UI)

## Additional Resources

### External Documentation
- [Twig Documentation](https://twig.symfony.com/doc/3.x/)
- [MeekroDB Documentation](https://meekro.com/)
- [FastRoute Documentation](https://github.com/nikic/FastRoute)
- [Vue.js 2 Guide](https://v2.vuejs.org/v2/guide/)
- [Bootstrap 5 Documentation](https://getbootstrap.com/docs/5.3/)

### Community
- **GitHub Repository:** [phpVB on GitHub](#)
- **Issues:** Report bugs and request features
- **Discussions:** Ask questions and share ideas
- **Wiki:** Community-contributed documentation

### Support
- **Documentation:** This wiki
- **Example Apps:** `apps/examples/`
- **Source Code:** Browse framework source for details
- **Error Logs:** Check Apache and PHP error logs

## Contributing

We welcome contributions! Please:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request
5. Follow PSR-4 and framework conventions

## License

phpVB Framework is licensed under Copyleft (eGov Lab UI).

---

**Last Updated:** Februari 2026
**Framework Version:** 5.0.2
**Documentation Version:** 2.0

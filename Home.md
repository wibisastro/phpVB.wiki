# Welcome to phpVB Framework Wiki

**phpVB** (PHP Vue Bulma) adalah framework web modern untuk pengembangan aplikasi pemerintahan Indonesia.

## What is phpVB?

phpVB adalah framework MVC (Model-View-Controller) yang dibangun dengan:
- **PHP 8.4+** - Backend logic & database
- **Vue.js** - Reactive frontend
- **Bulma/Bootstrap CSS** - Modern UI framework
- **Twig** - Template engine
- **MeekroDB** - Database abstraction
- **FastRoute** - URL routing
- **DI Container** - Dependency injection & service management (v5.0.2+)
- **Interface Contracts** - Clean architecture boundaries (v5.0.2+)

## History

| Year | Version | Name | Milestone |
|------|---------|------|-----------|
| 2001 | 0.1.0 | phpMember | Public release (GPL license) |
| 2007-2011 | 2.x | phpFramewerk | Major improvements |
| 2014 | 3.0 | phpFramewerk | KPU publication version |
| 2017 | 4.0 | gov2framework | PSR-4, FastRoute, Twig |
| 2021 | 4.1-4.2 | phpVB | Keycloak, components |
| 2026 | 5.0.1 | phpVB | PHP 8.4, Enums, typed exceptions, testing |
| 2026 | 5.0.2 | phpVB | DI Container, Contracts, HTTP layer, Config system |

**Original Author:** Wibisono Sastrodiwiryo (wibi@alumni.ui.ac.id)  
**Organization:** eGov Lab UI / Cyber Gov Labs  
**License:** Copyleft (eGov Lab UI)

## Key Features

### 🎯 Government-Ready
- Built-in authentication & authorization
- SSO (Single Sign-On) integration
- OAuth2/Keycloak support
- RBAC (Role-Based Access Control)
- Hierarchical data support (Provinsi → Kota → Kecamatan)
- Multi-tenant via domain configuration

### 🚀 Rapid Development
- MVC architecture
- CRUD generators
- Reusable UI components (7 built-in)
- Template inheritance (Twig)
- Vue.js integration
- Pagination & search components

### 🔒 Security
- JWT session management
- SQL injection protection (prepared statements)
- XSS protection (auto-escaping)
- CSRF protection
- Role-based access control
- Superuser system

### 📊 Database
- MeekroDB abstraction layer
- DatabaseInterface contract for swappable backends
- XML-based + .env configuration
- Support for hierarchical data
- Transaction support
- Query builder
- DatabaseConfig value object (MySQL, PostgreSQL, SQLite, SQL Server)

### 🎨 Modern UI
- Bulma CSS framework (default)
- Bootstrap 4 support
- Responsive design
- Vue.js reactive components
- Icon support (Font Awesome)

## Architecture

```
┌─────────────────────────────────────────┐
│          HTTP Request                   │
└───────────────┬─────────────────────────┘
                │
┌───────────────▼─────────────────────────┐
│     public/index.php (Entry Point)      │
└───────────────┬─────────────────────────┘
                │
┌───────────────▼─────────────────────────┐
│     Application::create() → boot()      │
│  • DI Container setup                   │
│  • Register core services               │
│  • Load config (.env + XML)             │
│  • Register ExceptionHandler            │
│  • Populate legacy globals              │
└───────────────┬─────────────────────────┘
                │
┌───────────────▼─────────────────────────┐
│     Application::run()                  │
│  • Create Request from globals          │
│  • Load routes (XML)                    │
│  • Router::dispatch() → RouteResult     │
│  • Resolve handler via Container        │
│  • Instantiate Controller               │
│  • Create Session/Options/Survey        │
└───────────────┬─────────────────────────┘
                │
┌───────────────▼─────────────────────────┐
│    Controller Execution                 │
│  • Authenticate user                    │
│  • Execute business logic               │
│  • Prepare data                         │
└───────────────┬─────────────────────────┘
                │
┌───────────────▼─────────────────────────┐
│         Response                        │
│  • Page: Twig render()                  │
│  • AJAX: Response::json()               │
└─────────────────────────────────────────┘
```

## Quick Example

### 1. Create Simple Page

**Model** (`apps/hello/model/index.php`):
```php
<?php namespace App\hello\model;

class index extends \Gov2lib\document {
    function __construct () {
        $this->templateDir = __DIR__."/../view";
        $path = explode("\\", __CLASS__);
        $this->className = $path[sizeof($path)-1];
        $this->controller = __DIR__."/../".$this->className.".php";
    }
}
```

**Controller** (`apps/hello/index.php`):
```php
<?php namespace App\hello;

class index {
    function index () {
        global $doc;
        $doc->body("pageTitle", "Hello World");
        $doc->body("message", "Welcome to phpVB!");
    }
}
```

**View** (`apps/hello/view/index.html`):
```twig
<div class="container">
    <h1 class="title">{{ pageTitle }}</h1>
    <p class="subtitle">{{ message }}</p>
</div>
```

**Route** (`apps/hello/xml/route.xml`):
```xml
<route>
    <method>GET</method>
    <uri>/hello</uri>
    <handler>hello\model\index</handler>
</route>
```

Access: `http://localhost/hello`

### 2. CRUD Example

**Model** with database:
```php
class items extends \Gov2lib\crudModel {
    function __construct () {
        global $config;
        // ... setup ...
        parent::__construct(trim($config->domain->attr['dsn']));
        $this->tbl->table = "items";
    }
}
```

**Controller** with CRUD:
```php
class items {
    function browse($vars) {
        global $self, $doc;
        return $doc->responseGet($self->doBrowse($vars['scroll']));
    }
    
    function add($data) {
        global $self, $doc;
        $id = $self->doAdd($data);
        return $doc->response("is-success", "refreshTable", $id);
    }
}
```

## Built-in Applications

| App | Purpose | Features |
|-----|---------|----------|
| **home** | Default dashboard | Landing page, API key display |
| **gov2login** | Authentication | Login, user management, RBAC, privilege |
| **gov2option** | Configuration | Options management, control panel |
| **gov2survey** | Surveys | Questionnaire builder, response collection |
| **components** | UI Components | 7 reusable components (nav, table, pagination, etc) |

## Built-in Components

1. **gov2nav** - Navigation menu & breadcrumb
2. **gov2notification** - Alert/notification system
3. **gov2search** - Search interface
4. **gov2table** - Data table with AJAX
5. **gov2pagination** - Pagination controls
6. **gov2formfield** - Dynamic form fields
7. **gov2button** - Standardized buttons

## Technology Stack

### Backend
- **PHP** 8.4+ - Core language
- **Composer** - Dependency management
- **MeekroDB** 2.5.1 - Database ORM
- **FastRoute** 1.3+ - URL routing
- **Twig** 3.20+ - Template engine
- **JWT** (firebase/php-jwt) - Session tokens
- **Guzzle** 7.8+ - HTTP client
- **OAuth2** (league/oauth2-client) - Authentication
- **phpdotenv** 5.6+ - Environment variable management

### Frontend
- **Vue.js** 2.x - Reactive framework
- **Axios** - HTTP requests
- **Bulma** - CSS framework
- **Font Awesome** - Icons

### Database
- **MySQL** 5.7+ / **MariaDB** 10.3+

### Web Server
- **Apache** 2.4+ with mod_rewrite

## Use Cases

phpVB Framework ideal untuk:

✅ **Aplikasi Publik**
- Layanan publik online
- Portal informasi
- Sistem pengaduan
- Survey & kuesioner

✅ **Internal Tools**
- Dashboard monitoring
- Reporting system
- Data management
- Workflow automation

## Production Usage

phpVB telah digunakan di berbagai instansi pemerintah:
- KPU (Sidalih v3)
- BAPPENAS (KRISNA v2)
- KemenPAN-RB (SAKIP next gen)
- Various Pemda (Local governments)

## Getting Started

### Prerequisites
- PHP 8.4 or higher
- MySQL/MariaDB 5.7+
- Apache with mod_rewrite
- Composer

### Installation
```bash
# Clone repository
git clone https://github.com/org/phpVB.git

# Install dependencies
composer install

# Configure environment
cp core/config/config.local.xml.example core/config/config.local.xml

# Setup database
mysql -u root -p < schema.sql

# Configure Apache virtual host
# Access: http://phpvb.local
```

See [Quick Start Guide](02-Quick-Start) for detailed instructions.

## Documentation

### Getting Started
- **[Quick Start](02-Quick-Start)** - Installation & first app
- **[Architecture](03-Architecture)** - Framework overview

### Core Concepts
- **[MVC Guide](04-MVC-Guide)** - Models, Views, Controllers
- **[Templates](05-Templates)** - Working with Twig
- **[Database](06-Database)** - MeekroDB operations

### Features
- **[Authentication](07-Authentication)** - Auth & RBAC
- **[Components](08-Components)** - UI components
- **[Troubleshooting](09-Troubleshooting)** - Common issues

## Support

### Documentation
- 📚 [Complete Documentation](00-Documentation-Index)
- 💡 [Quick Start Guide](02-Quick-Start)
- ❓ [Troubleshooting](09-Troubleshooting)

### Community
- 🐛 Report bugs on GitHub Issues
- 💬 Ask questions in Discussions
- 📖 Browse Wiki for examples

### Contact
- **Email:** wibi@alumni.ui.ac.id
- **Organization:** eGov Lab UI

## Contributing

We welcome contributions!
- Report bugs
- Suggest features
- Submit pull requests
- Improve documentation
- Share your projects

## License

phpVB Framework is licensed under **Copyleft (eGov Lab UI)**.

---

## Quick Links

- [Installation Guide](02-Quick-Start#installation)
- [Create First App](02-Quick-Start#creating-your-first-app)
- [CRUD Tutorial](04-MVC-Guide#example-2-crud-with-database)
- [Component Guide](08-Components)
- [API Reference](00-Documentation-Index#framework-reference)
---

**Welcome to phpVB!** 🚀

Start building government applications with modern PHP framework.

[Get Started →](02-Quick-Start)

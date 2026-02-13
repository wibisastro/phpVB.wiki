# Welcome to phpVB Framework Wiki

**phpVB** (PHP Vue Bulma) adalah framework web modern untuk pengembangan aplikasi pemerintahan Indonesia.

## What is phpVB?

phpVB adalah framework MVC (Model-View-Controller) yang dibangun dengan:
- **PHP 8.1+** - Backend logic & database
- **Vue.js** - Reactive frontend
- **Bulma CSS** - Modern UI framework
- **Twig** - Template engine
- **MeekroDB** - Database abstraction
- **FastRoute** - URL routing

## History

| Year | Version | Name | Milestone |
|------|---------|------|-----------|
| 2001 | 0.1.0 | phpMember | Public release (GPL license) |
| 2007-2011 | 2.x | phpFramewerk | Major improvements |
| 2014 | 3.0 | phpFramewerk | KPU publication version |
| 2017 | 4.0 | gov2framework | PSR-4, FastRoute, Twig |
| 2021 | 4.1-4.2 | phpVB | Keycloak, components |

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
- XML-based configuration
- Support for hierarchical data
- Transaction support
- Query builder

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
│        Bootstrap & Configuration        │
│  • Load config (environment detection)  │
│  • Composer autoload (PSR-4)            │
│  • Initialize routing (FastRoute)       │
│  • Initialize templates (Twig)          │
└───────────────┬─────────────────────────┘
                │
┌───────────────▼─────────────────────────┐
│         Route Dispatch                  │
│  • Match route                          │
│  • Instantiate Model                    │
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
│  • AJAX: JSON response                  │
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
- **PHP** 8.1+ - Core language
- **Composer** - Dependency management
- **MeekroDB** 2.5.1 - Database ORM
- **FastRoute** 1.2+ - URL routing
- **Twig** 3.20+ - Template engine
- **JWT** (firebase/php-jwt) - Session tokens
- **Guzzle** - HTTP client
- **OAuth2** (league/oauth2-client) - Authentication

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

✅ **Sistem Informasi Pemerintahan**
- SIMPEG (Kepegawaian)
- SIPD (Perencanaan & Penganggaran)
- E-Office (Surat menyurat)
- Asset Management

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
- KPU (Komisi Pemilihan Umum)
- BKN (Badan Kepegawaian Negara)
- BPPT (Badan Pengkajian dan Penerapan Teknologi)
- Various Pemda (Local governments)

## Getting Started

### Prerequisites
- PHP 8.1 or higher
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

See [Quick Start Guide](02-Quick-Start.md) for detailed instructions.

## Documentation

### Getting Started
- **[Quick Start](02-Quick-Start.md)** - Installation & first app
- **[Architecture](03-Architecture.md)** - Framework overview

### Core Concepts
- **[MVC Guide](04-MVC-Guide.md)** - Models, Views, Controllers
- **[Templates](05-Templates.md)** - Working with Twig
- **[Database](06-Database.md)** - MeekroDB operations

### Features
- **[Authentication](07-Authentication.md)** - Auth & RBAC
- **[Components](08-Components.md)** - UI components
- **[Troubleshooting](09-Troubleshooting.md)** - Common issues

### Training
- **[Training Slides](Training-Slide-Outline.md)** - 2-3 day training program

## Support

### Documentation
- 📚 [Complete Documentation](00-Documentation-Index.md)
- 💡 [Quick Start Guide](02-Quick-Start.md)
- ❓ [Troubleshooting](09-Troubleshooting.md)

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

- [Installation Guide](02-Quick-Start.md#installation)
- [Create First App](02-Quick-Start.md#creating-your-first-app)
- [CRUD Tutorial](04-MVC-Guide.md#example-2-crud-with-database)
- [Component Guide](08-Components.md)
- [API Reference](00-Documentation-Index.md#framework-reference)
- [Training Materials](Training-Slide-Outline.md)

---

**Welcome to phpVB!** 🚀

Start building government applications with modern PHP framework.

[Get Started →](02-Quick-Start.md)

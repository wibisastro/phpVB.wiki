# Architecture Overview

Penjelasan lengkap tentang arsitektur phpVB Framework.

## Framework Architecture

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
│        Application::create() → boot() [v5.0.2]         │
│  • DI Container: register all core services             │
│  • AppConfig: load .env + XML config                    │
│  • ExceptionHandler: register global handler            │
│  • Populate legacy globals ($config, $publickey, STAGE) │
│                                                         │
│  (Legacy path: core/init/index.php still supported)     │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│          Application::run() [v5.0.2]                    │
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
│   │   ├── Application.php  # Bootstrap class (v5.0.2)
│   │   ├── helpers.php      # Global helper functions (v5.0.1)
│   │   ├── Container/       # DI Container (v5.0.2)
│   │   │   ├── Container.php
│   │   │   └── ServiceProvider.php
│   │   ├── Contracts/       # Interfaces (v5.0.2)
│   │   │   ├── ConfigInterface.php
│   │   │   ├── DatabaseInterface.php
│   │   │   ├── SessionInterface.php
│   │   │   ├── RouterInterface.php
│   │   │   ├── RendererInterface.php
│   │   │   ├── RouteResult.php
│   │   │   └── RouteStatus.php
│   │   ├── Http/            # HTTP layer (v5.0.2)
│   │   │   ├── Request.php
│   │   │   ├── Response.php
│   │   │   ├── Router.php
│   │   │   └── ExceptionHandler.php
│   │   ├── Config/          # Config system (v5.0.2)
│   │   │   ├── AppConfig.php
│   │   │   └── DatabaseConfig.php
│   │   ├── Enums/           # PHP 8.1 Enums (v5.0.1)
│   │   │   ├── UserRole.php
│   │   │   ├── UserStatus.php
│   │   │   ├── HttpMethod.php
│   │   │   └── NotificationType.php
│   │   ├── Exceptions/      # Typed exceptions (v5.0.1)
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
│   ├── template/            # Twig themes
│   │   ├── bulma/           # Bulma CSS theme (default)
│   │   ├── bootstrap/       # Bootstrap 4 theme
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

#### Environment Detection

Framework mendeteksi environment berdasarkan domain name. Sejak v5.0.2, tersedia dua mekanisme:

**Modern (v5.0.2) — AppConfig:**

```php
// Auto-detect stage dari domain mapping + .env support
$config = new \Gov2lib\Config\AppConfig($configDir, $_SERVER['SERVER_NAME']);
$stage = $config->getStage();       // 'local', 'dev', 'prod'
$host = $config->get('database.host'); // dot-notation access
```

**Legacy — XML config:**

```php
// core/config/index.php
$stages = array('local', 'dev', 'build', 'prod');

foreach($stages AS $stage) {
    $config = simplexml_load_file("config.".$stage.".xml");
    if ($config->domain->{$_SERVER["SERVER_NAME"]}) {
        define('STAGE', $stage);
        break;
    }
}
```

#### Config XML Structure

```xml
<!-- core/config/config.local.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<config>
    <secure>false</secure>
    <webroot>/</webroot>
    
    <domain>
        <localhost dsn="master" level="0" id="0" shift="ALL">
            home
        </localhost>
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
{% extends "bulmaLayout.html" %}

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

1. `core/template/bulma/` (default)
2. `core/template/bootstrap/`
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

### 2. Dependency Injection (v5.0.2)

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

### 7. Application Bootstrap (v5.0.2)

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

### 8. HTTP Layer (v5.0.2)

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

### 9. Interface Contracts (v5.0.2)

Setiap layer inti memiliki interface contract, memungkinkan penggantian implementasi:

```php
// ConfigInterface — bisa XML, .env, atau custom
$config->get('database.host');
$config->getStage();

// DatabaseInterface — bisa MeekroDB, PDO, atau Supabase
$db->query("SELECT * FROM users WHERE id = ?", [$id]);
$db->insert('users', ['nama' => 'John']);

// SessionInterface — bisa JWT cookie atau Supabase Auth
$session->isAuthenticated();
$session->getUserRole(); // returns UserRole enum

// RouterInterface — bisa FastRoute atau custom
$router->dispatch($request);
```

### 10. Typed Exceptions (v5.0.1)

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

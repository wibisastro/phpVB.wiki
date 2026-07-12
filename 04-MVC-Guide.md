# MVC Guide

Panduan lengkap implementasi Model-View-Controller di phpVB Framework.

## MVC Architecture

phpVB menggunakan MVC pattern dengan enhancement untuk aplikasi enterprise:

```
Request → Router → Model → Controller → View → Response
                     ↓         ↓
                  Database  Business
                            Logic
```

## Models

Models mengelola data, business logic, dan database operations.

### Model Base Classes

#### 1. Gov2lib\document

Base class paling dasar, untuk model tanpa database:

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

**Capabilities:**
- Template management
- Content registration
- Component loading
- Error handling

Ini base class untuk **app tier statis** (v5.0.3): tanpa `dsnSource.{stage}.xml` dan tanpa `dbTables.xml`, app tetap jalan penuh — konten dari `body('readMD')`, data file via `Gov2lib\fileSource` (lihat [06-Database → fileSource](06-Database)), konfigurasi via `apps/{app}/xml/options.xml` (lihat [12-Options](12-Options)).

#### 2. Gov2lib\dsnSource

Extends `document`, menambahkan database connection:

```php
<?php namespace App\myapp\model;

use DB;

class index extends \Gov2lib\dsnSource {
    function __construct ($_dsn="") {
        global $config;
        $this->templateDir = __DIR__."/../view";
        $path = explode("\\", __CLASS__);
        $this->className = $path[sizeof($path)-1];
        $this->controller = __DIR__."/../".$this->className.".php";
        
        // Connect to database
        parent::__construct();
        list($_link_id, $_name) = $this->connectDB($config->domain->attr['dsn']);
        
        // Load table mappings
        $this->tbl = new \stdClass();
        // Tables available as $this->tbl->tablename
    }
}
```

**Additional Capabilities:**
- Database connection via DSN
- Table mapping from XML
- MeekroDB integration
- Query helpers

#### 3. Gov2lib\crudModel

Extends `dsnSource`, menambahkan CRUD operations:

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
        
        // Connect and set table
        parent::__construct(trim($config->domain->attr['dsn']));
        $this->tbl->table = "my_table";
    }
}
```

**Additional Capabilities:**
- `doAdd($data)` - Insert record
- `doRead($id)` - Read single record
- `doUpdate($data)` - Update record
- `doDel($id)` - Delete record
- `doBrowse($scroll, $parent_id)` - Paginated browse
- `doCountChildren($parent_id)` - Count records
- Hierarchical data support (parent/child)
- Breadcrumb generation

#### Jalur Model per Tier Datasource

Base class yang sama melayani ketiga tier ([21-Data-Tiers](21-Data-Tiers)):

| Tier | Base class | Jalur data |
|------|-----------|------------|
| 1 — FILE (statis) | `document` (+ `Gov2lib\fileSource`) | File lokal, tanpa DSN |
| 2 — SQL (driver `meekro`) | `crudModel` / `crudHandler` | SQL via `MeekroAdapter` (byte-identik dengan sebelum refactor) |
| 3 — REST (driver `supabase`) | `crudModel` / `crudHandler` **yang sama** | REST via `repo()` — method CRUD driver-branch otomatis (v5.0.6) |

Ganti tier 2 ↔ 3 cukup ubah `<driver>` di `dsnSource.{stage}.xml`; model tidak di-override (contoh: `apps/gov2gajah`). Operasi join-heavy (`doTagging`, `doBrowseTags`, `resolveWilayahHierarchy`) meekro-only — di supabase melempar `UnsupportedDriverOperationException`.

### Model Structure

#### Required Properties

```php
class mymodel extends \Gov2lib\crudModel {
    function __construct () {
        // Required: Template directory
        $this->templateDir = __DIR__."/../view";
        
        // Required: Class name (auto-extracted)
        $path = explode("\\", __CLASS__);
        $this->className = $path[sizeof($path)-1];
        
        // Required: Controller file path
        $this->controller = __DIR__."/../".$this->className.".php";
        
        // Required for DB models: Table object
        $this->tbl = new \stdClass();
        
        // Initialize parent
        parent::__construct(trim($config->domain->attr['dsn']));
        
        // Set primary table
        $this->tbl->table = "table_name";
    }
}
```

#### Custom Methods

```php
class crud extends \Gov2lib\crudModel {
    // Setup Vue.js data for pagination
    function loadTable(): void {
        $GLOBALS['vueData']['geturl'] = '/myapp/crud';
        $GLOBALS['vueData']['itemPerPage'] = 50;
        $GLOBALS['vueData']['interval'] = array(50, 100, 200);
        $GLOBALS['vueData']['scrollInterval'] = $this->scrollInterval;
    }

    // Custom query with joins
    function getRecords($scroll, $filter = "") {
        $scrolled = $this->scroll($scroll);
        $where = $filter ? "WHERE status = %s" : "";
        
        try {
            $_query = "SELECT t1.*, t2.category_name 
                      FROM {$this->tbl->table} t1
                      LEFT JOIN categories t2 ON t1.category_id = t2.id
                      $where
                      ORDER BY t1.id DESC 
                      LIMIT $scrolled";
            
            if ($filter) {
                return DB::query($_query, $filter);
            }
            return DB::query($_query);
        } catch (\MeekroDBException $e) {
            $this->exceptionHandler($e->getMessage());
        }
    }

    // Custom validation
    function validateData($data) {
        $errors = [];
        
        if (empty($data['nama'])) {
            $errors['nama'] = 'Nama harus diisi';
        }
        
        if (!empty($data['email']) && !filter_var($data['email'], FILTER_VALIDATE_EMAIL)) {
            $errors['email'] = 'Email tidak valid';
        }
        
        return $errors;
    }
}
```

### Database Operations

#### Using CRUD Methods

```php
// Create
$data = [
    'nama' => 'John Doe',
    'email' => 'john@example.com',
    'status' => 'active'
];
$id = $self->doAdd($data);

// Read
$record = $self->doRead($id);

// Update
$data['id'] = $id;
$data['nama'] = 'Jane Doe';
$self->doUpdate($data);

// Delete
$self->doDel($id);

// Browse with pagination
$records = $self->doBrowse($page, $parent_id);

// Count
$count = $self->doCountChildren($parent_id);
```

#### Using MeekroDB Directly

```php
// Simple select
$results = DB::query("SELECT * FROM %b WHERE status=%s", 
    $this->tbl->table, 'active');

// With placeholders
$user = DB::queryFirstRow("SELECT * FROM %b WHERE id=%i", 
    $this->tbl->table, $user_id);

// Insert
DB::insert($this->tbl->table, [
    'nama' => 'Test',
    'created_at' => DB::sqleval('NOW()')
]);
$id = DB::insertId();

// Update
DB::update($this->tbl->table, 
    ['status' => 'inactive'], 
    "id=%i", $id);

// Delete
DB::delete($this->tbl->table, "id=%i", $id);

// WhereClause builder
$where = new \WhereClause('and');
$where->add("status=%s", 'active');
$where->add("created_at >= %s", '2024-01-01');
$results = DB::query("SELECT * FROM %b WHERE %l", 
    $this->tbl->table, $where);
```

### Hierarchical Data

Framework support parent-child relationships:

```php
// Add with parent
$data = [
    'nama' => 'Provinsi Jawa Barat',
    'parent_id' => 0,
    'level' => 1
];
$prov_id = $self->doAdd($data);

// Add child
$data = [
    'nama' => 'Kota Bandung',
    'parent_id' => $prov_id,
    'level' => 2
];
$kota_id = $self->doAdd($data);

// Browse by parent
$children = $self->doBrowse($page, $prov_id);

// Count children
$count = $self->doCountChildren($prov_id);

// Build breadcrumb
$breadcrumb = $self->setBreadcrumb($kota_id, 'nama', 'id');
// Returns: [['id' => 0, 'nama' => 'Root'], ['id' => $prov_id, 'nama' => 'Jawa Barat'], ...]
```

## Controllers

Controllers handle HTTP requests dan coordinate antara models dan views.

### Controller Structure

```php
<?php namespace App\myapp;

class crud {
    function __construct () {
        global $self;
        // Load components if needed
        $self->takeAll("components");
    }

    // Index page (GET /myapp/crud)
    function index () {
        global $self, $doc;
        
        // Authenticate user
        $self->ses->authenticate('member');
        
        // Load navigation
        $self->take("components", "gov2nav", "setDefaultNav");
        
        // Set page data
        $doc->body("pageTitle", 'CRUD Management');
        $doc->body("subTitle", 'Manage your data');
        
        // Setup Vue.js data
        $self->loadTable();
        
        // Register templates
        $self->gov2notification->content();
        $self->content();
        $self->gov2pagination->content();
    }

    // Browse data (AJAX GET /myapp/crud/browse/1)
    function browse ($vars) {
        global $self, $doc;
        $data = $self->getRecords($vars['scroll']);
        return $doc->responseGet($data);
    }

    // Read single (AJAX GET /myapp/crud/read/123)
    function read ($vars) {
        global $self, $doc;
        $data = $self->doRead($vars['id']);
        return $doc->responseGet($data);
    }

    // Count records (AJAX GET /myapp/crud/count)
    function count ($vars) {
        global $self, $doc;
        $data = $self->doCountChildren();
        return $doc->responseGet($data);
    }

    // Add new (POST /myapp/crud with cmd=add)
    function add ($data) {
        global $self, $doc;
        
        // Validate (modern: throw ValidationException)
        $errors = $self->validateData($data);
        if (!empty($errors)) {
            // v5.0.1+: throw new \Gov2lib\Exceptions\ValidationException($errors);
            // Legacy:
            $doc->error = $errors;
            $response = $doc->response("is-danger", "showErrors");
            header("HTTP/1.1 422 Validation Failed");
            return $response;
        }

        // Save
        $_id = $self->doAdd($data);
        return $doc->response("is-success", "refreshTable", $_id);
    }

    // Update (POST /myapp/crud with cmd=update)
    function update ($data) {
        global $self, $doc;

        // Validate (modern: throw ValidationException)
        $errors = $self->validateData($data);
        if (!empty($errors)) {
            // v5.0.1+: throw new \Gov2lib\Exceptions\ValidationException($errors);
            // Legacy:
            $doc->error = $errors;
            $response = $doc->response("is-danger", "showErrors");
            header("HTTP/1.1 422 Validation Failed");
            return $response;
        }
        
        // Update
        $self->doUpdate($data);
        return $doc->response("is-success", "refreshTable");
    }

    // Delete (POST /myapp/crud with cmd=del)
    function del ($data) {
        global $self, $doc;
        $self->doDel($data['id']);
        return $doc->response("is-success", "refreshTable");
    }
}
```

### Controller Patterns

#### 1. Page Controller (Render HTML)

```php
function index () {
    global $self, $doc;
    
    // Authenticate
    $self->ses->authenticate('member');
    
    // Set page data
    $doc->body("pageTitle", 'My Page');
    $doc->body("records", $self->getRecords(1));
    
    // Register content
    $self->content("mypage.html");
    
    // Framework will call $doc->render() automatically
}
```

#### 2. AJAX Controller (Return JSON)

```php
function getData ($vars) {
    global $self, $doc;
    
    // Fetch data
    $data = $self->fetchSomeData($vars['id']);
    
    // Return JSON
    return $doc->responseGet($data);
    
    // Framework will json_encode() and output
}
```

#### 3. Form Submit Controller (Process POST)

```php
function save ($data) {
    global $self, $doc;
    
    // Remove cmd from data
    unset($data['cmd']);
    
    // Process
    $id = $self->doAdd($data);
    
    // Return JSON response
    if ($id) {
        return $doc->response("is-success", "refreshTable", $id);
    } else {
        return $doc->response("is-danger", "showError");
    }
}
```

#### 4. API Controller (Bearer Token Auth)

```php
class api {
    function __construct () {
        global $self;
        // Validate API token
        $self->authorize();
    }

    function getData ($vars) {
        global $self, $doc;
        
        // Check dataset permission
        if (!in_array('mydata', $self->token->dataset)) {
            return $doc->responseAuth(['error' => 'Unauthorized']);
        }
        
        $data = $self->fetchData($vars['id']);
        return $doc->responseGet($data);
    }
}
```

### Response Helpers

#### Legacy Response (via $doc)

```php
// Success
$response = $doc->response("is-success", "refreshTable", $id);
// {
//   "class": "is-success",
//   "notification": "Operasi berhasil dengan ID 123",
//   "callback": "refreshTable",
//   "id": 123
// }

// Error
$response = $doc->response("is-danger", "showError");
header("HTTP/1.1 422 Unprocessable Entity");
return $response;

// Data
$response = $doc->responseGet($data);
// Returns $data as-is

// Auth error
return $doc->responseAuth(['error' => 'Unauthorized']);
```

#### Modern Response (v5.0.2+ Http\Response)

Sejak v5.0.2, tersedia static helper class `Gov2lib\Http\Response`:

```php
use Gov2lib\Http\Response;

// JSON response
Response::json(['data' => $records]);

// Success response
Response::success('Data berhasil disimpan', $id);

// Error response
Response::error('Validasi gagal', 422, $errors);

// Redirect
Response::redirect('/dashboard');
```

Kedua pattern (legacy `$doc->response()` dan modern `Response::`) tetap didukung.

## Views

Views adalah Twig templates yang render HTML.

### View Structure

```
apps/myapp/view/
├── body.html           # Optional: custom body layout
├── index.html          # Main content template
├── form.html           # Form template
├── table.html          # Table template
└── detail.html         # Detail view template
```

### Template Inheritance

#### Custom Body Layout

```twig
{# apps/myapp/view/body.html #}
{% extends "cubeLayout.html" %}

{% block head %}
    {{ parent() }}
    {% include('cubeHead.html') %}
    <link rel="stylesheet" href="/css/myapp.css">
{% endblock %}

{% block header %}
    {% include('cubeHeader.html') %}
{% endblock %}

{% block content %}
    <div class="container">
        {% for item in contents %}
            {% include(item) %}
        {% endfor %}
    </div>
{% endblock %}

{% block js %}
    {{ parent() }}
    {% include('cubeJS.html') %}
    <script src="/js/myapp.js"></script>
{% endblock %}
```

#### Content Template

```twig
{# apps/myapp/view/index.html #}
<div class="section">
    <h1 class="title">{{ pageTitle }}</h1>
    {% if subTitle %}
        <h2 class="subtitle">{{ subTitle }}</h2>
    {% endif %}

    <div id="app">
        {# Vue.js powered content #}
        <div class="box">
            <table class="table is-fullwidth">
                <thead>
                    <tr>
                        <th>ID</th>
                        <th>Nama</th>
                        <th>Status</th>
                        <th>Actions</th>
                    </tr>
                </thead>
                <tbody>
                    <tr v-for="item in records" :key="item.id">
                        <td>${ item.id }</td>
                        <td>${ item.nama }</td>
                        <td>${ item.status }</td>
                        <td>
                            <button @click="editItem(item)" class="button is-small">
                                Edit
                            </button>
                            <button @click="deleteItem(item.id)" class="button is-small is-danger">
                                Delete
                            </button>
                        </td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>
</div>

<script>
var app = new Vue({
    el: '#app',
    delimiters: ['${', '}'],
    data: {{ vueData|raw }},
    created: function() {
        this.loadData();
        {{ vueCreated|raw }}
    },
    methods: {
        loadData: function() {
            axios.get(this.geturl + '/browse/1')
                .then(response => {
                    this.records = response.data;
                });
        },
        editItem: function(item) {
            // Edit logic
        },
        deleteItem: function(id) {
            if (confirm('Delete this item?')) {
                axios.post(this.geturl, {cmd: 'del', id: id})
                    .then(response => {
                        eventBus.$emit('openNotif', response.data);
                        this.loadData();
                    });
            }
        },
        {{ vueMethods|raw }}
    }
});
</script>
```

### Using Components

```twig
{# Include reusable components #}
{% include('@components/gov2nav.html') %}
{% include('@components/gov2notification.html') %}
{% include('@components/gov2table.html') %}
{% include('@components/gov2pagination.html') %}
```

### Template Variables

```php
// In controller
$doc->body("pageTitle", "My Page");
$doc->body("records", $data);
$doc->body("user", $self->ses->val);

// Multiple variables
$doc->vars([
    'pageTitle' => 'My Page',
    'records' => $data,
    'total' => count($data)
]);
```

```twig
{# In template #}
<h1>{{ pageTitle }}</h1>
<p>Total: {{ total }}</p>

{% for record in records %}
    <div>{{ record.nama }}</div>
{% endfor %}

<p>Welcome, {{ user.fullname }}</p>
```

## MVC Flow Examples

### Example 1: Simple Page

**Route:**
```xml
<route>
    <method>GET</method>
    <uri>/myapp</uri>
    <handler>myapp\model\index</handler>
</route>
```

**Model:**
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

**Controller:**
```php
<?php namespace App\myapp;

class index {
    function index () {
        global $doc;
        $doc->body("pageTitle", "Welcome");
        $doc->body("message", "Hello World");
    }
}
```

**View:**
```twig
<div class="container">
    <h1>{{ pageTitle }}</h1>
    <p>{{ message }}</p>
</div>
```

**Result:** `GET /myapp` renders page with title and message.

### Example 2: CRUD with Database

**Model:**
```php
<?php namespace App\myapp\model;

use DB;

class items extends \Gov2lib\crudModel {
    function __construct () {
        global $config;
        $this->templateDir = __DIR__."/../view";
        $path = explode("\\", __CLASS__);
        $this->className = $path[sizeof($path)-1];
        $this->controller = __DIR__."/../".$this->className.".php";
        $this->tbl = new \stdClass();
        parent::__construct(trim($config->domain->attr['dsn']));
        $this->tbl->table = "items";
    }

    function getRecords($scroll) {
        $scrolled = $this->scroll($scroll);
        return DB::query("SELECT * FROM {$this->tbl->table} ORDER BY id DESC LIMIT $scrolled");
    }
}
```

**Controller:**
```php
<?php namespace App\myapp;

class items {
    function index () {
        global $self, $doc;
        $self->ses->authenticate('member');
        $doc->body("pageTitle", "Items");
        $self->content();
    }

    function browse ($vars) {
        global $self, $doc;
        return $doc->responseGet($self->getRecords($vars['scroll']));
    }

    function add ($data) {
        global $self, $doc;
        $id = $self->doAdd($data);
        return $doc->response("is-success", "refreshTable", $id);
    }
}
```

**Routes:**
```xml
<route><method>GET</method><uri>/myapp/items</uri><handler>myapp\model\items</handler></route>
<route><method>GET</method><uri>/myapp/items/{cmd}/{scroll}</uri><handler>myapp\model\items</handler></route>
<route><method>POST</method><uri>/myapp/items</uri><handler>myapp\model\items</handler></route>
```

**Flow:**
1. `GET /myapp/items` → Render page
2. `GET /myapp/items/browse/1` → Return JSON data
3. `POST /myapp/items` with `cmd=add` → Insert and return JSON

## Best Practices

### Models

1. **Single Responsibility**: One model per table/resource
2. **Business Logic**: Put business logic in models, not controllers
3. **Validation**: Validate data in model methods
4. **Reusability**: Create helper methods for common operations
5. **Error Handling**: Use typed exceptions (v5.0.1+) atau try-catch dengan `exceptionHandler()`

### Controllers

1. **Thin Controllers**: Keep controllers thin, delegate to models
2. **Authentication**: Always authenticate at start of method
3. **Consistent Responses**: Use `$doc->response()` helpers atau `Response::` static methods (v5.0.2+)
4. **HTTP Status**: Set proper HTTP status codes -- gunakan typed exceptions (v5.0.1+) yang otomatis set status code
5. **No Business Logic**: Controllers coordinate, not implement

### Views

1. **Template Inheritance**: Use extends/blocks for layouts
2. **Component Reuse**: Use `@components` when possible
3. **Separation**: Keep JavaScript in separate files when complex
4. **Vue Delimiters**: Use `${ }` to avoid Twig conflicts
5. **Escape Output**: Twig auto-escapes, but be aware

## Next Steps

- 🎨 [Templates Guide](05-Templates) - Deep dive into Twig
- 🗄️ [Database Guide](06-Database) - Database operations
- 🔐 [Authentication](07-Authentication) - Auth and RBAC
- 🧩 [Components](08-Components) - Reusable components

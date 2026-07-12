# Components Guide

Panduan lengkap menggunakan reusable components di phpVB Framework.

## Peran Vue Components dalam Arsitektur Hybrid

Dalam arsitektur hybrid phpVB, Vue components adalah "perabotan interaktif" yang ditempatkan di dalam "kerangka rumah" yang dibangun oleh Twig. Setiap component memiliki tiga bagian:

1. **Model (PHP)** — Menyiapkan konfigurasi dan data awal, mendaftarkan template ke Twig
2. **View (Twig/HTML)** — Template HTML yang berisi markup Vue (`v-for`, `v-if`, `@click`, dll)
3. **Vue (JS)** — Optional `.vue` file untuk komponen yang lebih kompleks

Alur kerjanya:

```
PHP Controller                     Browser
     │                                │
     ├─ $self->takeAll("components")  │
     ├─ $self->gov2table->content()   │
     ├─ Setup vueData via $GLOBALS    │
     │                                │
     └─ Twig render layout ──────────→│ HTML tampil (layout + placeholder)
                                      │
                                      ├─ Vue mount pada #app
                                      ├─ Vue baca vueData dari Twig output
                                      ├─ Vue fetch data via AJAX ke PHP API
                                      └─ Vue render konten interaktif
```

**Prinsip penting:** Component PHP menyiapkan konfigurasi (URL endpoint, items per page, kolom tabel), Twig merender markup HTML+Vue directives, lalu Vue yang berjalan di browser menghidupkan interaktivitas.

## Built-in Components

phpVB menyediakan 7 reusable components di `apps/components/`:

| Component | Purpose | Files |
|-----------|---------|-------|
| gov2button | Button styles and actions | model/, view/, vue/ |
| gov2formfield | Dynamic form fields | model/, view/, vue/ |
| gov2nav | Navigation menu & breadcrumb | model/, view/, vue/ |
| gov2notification | Alert/notification system | model/, view/, vue/ |
| gov2pagination | Pagination controls | model/, view/, vue/ |
| gov2search | Search interface | model/, view/, vue/ |
| gov2table | Data table with AJAX | model/, view/, vue/ |

> **v3.0.1 (#6118 3b):** sumber `.vue` komponen inti pindah ke `frontend/src/components/` (Vue 3, dibundel Vite ke `dist/main.js`, teregistrasi global) — folder `apps/components/vue/` kini hanya berisi komponen jalur runtime (cube-chat-rag, gov2navbreadcrumb, menu-*, dll). Sisi PHP (`model/`, `view/`) TIDAK berubah. Lihat [Frontend Build](23-Frontend-Build).

## Loading Components

### Load All Components

```php
<?php namespace App\myapp;

class index {
    function __construct () {
        global $self;
        
        // Load all components
        $self->takeAll("components");
    }
}
```

### Load Specific Component

```php
// Load single component
$self->take("components", "gov2nav");

// Load and call method
$self->take("components", "gov2nav", "setDefaultNav");

// Load with parameters
$self->take("components", "gov2table", "demo", $params);
```

### In Template

```twig
{# Include component view #}
{% include('@components/gov2nav.html') %}
{% include('@components/gov2notification.html') %}
{% include('@components/gov2table.html') %}
```

## gov2nav - Navigation

Provides navigation menu and breadcrumb system.

### Setup

```php
// In controller constructor
$self->takeAll("components");

// In index method
$self->take("components", "gov2nav", "setDefaultNav");
```

### Menu Configuration

Create `apps/{app}/xml/menu.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<list>
    <menu>
        <caption>Dashboard</caption>
        <url>/myapp</url>
        <icon>fa-dashboard</icon>
    </menu>
    <menu>
        <caption>Data Management</caption>
        <url>/myapp/items</url>
        <icon>fa-database</icon>
    </menu>
    <menu>
        <caption>Reports</caption>
        <url>/myapp/reports</url>
        <icon>fa-chart-bar</icon>
    </menu>
    <menu>
        <caption>Settings</caption>
        <url>/myapp/settings</url>
        <icon>fa-cog</icon>
    </menu>
</list>
```

### Usage in Template

```twig
{# Navigation menu #}
{% include('@components/gov2nav.html') %}

{# Breadcrumb #}
{% include('@components/gov2navBreadcrumb.html') %}
```

### Custom Breadcrumb

```php
// Set custom breadcrumb
$doc->body("breadcrumb", [
    ['url' => '/myapp', 'text' => 'Home'],
    ['url' => '/myapp/items', 'text' => 'Items'],
    ['url' => '', 'text' => 'Detail']
]);
```

## gov2notification - Notifications

Global notification/alert system with Vue.js event bus.

### Setup

```php
// In controller
$self->gov2notification->content();
```

### Usage in Template

```twig
{# Include notification component #}
{% include('@components/gov2notification.html') %}
```

### Trigger from JavaScript

```javascript
// Success notification
eventBus.$emit('openNotif', {
    class: 'is-success',
    notification: 'Data saved successfully!'
});

// Error notification
eventBus.$emit('openNotif', {
    class: 'is-danger',
    notification: 'Error saving data'
});

// Info notification
eventBus.$emit('openNotif', {
    class: 'is-info',
    notification: 'Processing...'
});

// Warning notification
eventBus.$emit('openNotif', {
    class: 'is-warning',
    notification: 'Please review before saving'
});
```

### Trigger from PHP Response

```php
// Controller method
function save ($data) {
    global $self, $doc;
    
    $id = $self->doAdd($data);
    
    // Response with notification
    return $doc->response("is-success", "refreshTable", $id);
    // Notification automatically shown via eventBus
}
```

### Auto-close

```javascript
// Notification auto-closes after 5 seconds (default)
// Customize timeout:
eventBus.$emit('openNotif', {
    class: 'is-success',
    notification: 'Saved!',
    timeout: 3000  // 3 seconds
});
```

## gov2search - Search

Search interface with debounce and AJAX.

### Setup

```php
// In controller
$self->gov2search->content();

// Configure search URL
$GLOBALS['vueData']['searchUrl'] = '/myapp/items/search';
```

### Usage in Template

```twig
{% include('@components/gov2search.html') %}
```

### Search Handler

```php
// Controller method
function search ($vars) {
    global $self, $doc;
    
    $query = $_GET['q'] ?? '';
    
    if (strlen($query) < 3) {
        return $doc->responseGet([]);
    }
    
    $data = $self->searchItems($query);
    return $doc->responseGet($data);
}
```

### Model Search Method

```php
// In model
function searchItems($query) {
    $scrolled = $this->scroll(1);
    $search = "%$query%";
    
    try {
        return DB::query("
            SELECT * FROM {$this->tbl->table}
            WHERE (nama LIKE %s OR description LIKE %s)
            ORDER BY nama ASC
            LIMIT $scrolled
        ", $search, $search);
    } catch (\MeekroDBException $e) {
        $this->exceptionHandler($e->getMessage());
    }
}
```

### Custom Search

```javascript
// In your Vue app
methods: {
    doSearch: function() {
        axios.get(this.searchUrl + '?q=' + this.searchQuery)
            .then(response => {
                this.searchResults = response.data;
            });
    }
}
```

## gov2table - Data Table

Dynamic data table with AJAX loading, sorting, and actions.

### Setup

```php
// In controller
$self->gov2table->content();

// Configure table
$GLOBALS['vueData']['geturl'] = '/myapp/items';
$GLOBALS['vueData']['itemPerPage'] = 50;
$GLOBALS['vueData']['columns'] = [
    'id' => 'ID',
    'nama' => 'Nama',
    'kategori' => 'Kategori',
    'status' => 'Status'
];
```

### Usage in Template

```twig
{% include('@components/gov2table.html') %}
```

### Table Endpoints

```php
// Browse data (GET /myapp/items/browse/{page})
function browse ($vars) {
    global $self, $doc;
    $data = $self->getRecords($vars['scroll']);
    return $doc->responseGet($data);
}

// Count records (GET /myapp/items/count)
function count ($vars) {
    global $self, $doc;
    $data = $self->doCountChildren();
    return $doc->responseGet($data);
}
```

### Custom Table Template

```twig
<div id="app" v-cloak>
    <table class="table is-fullwidth is-striped">
        <thead>
            <tr>
                <th @click="sortBy('id')">ID</th>
                <th @click="sortBy('nama')">Nama</th>
                <th>Status</th>
                <th>Actions</th>
            </tr>
        </thead>
        <tbody>
            <tr v-for="item in records" :key="item.id">
                <td>${ item.id }</td>
                <td>${ item.nama }</td>
                <td>
                    <span class="tag" :class="getStatusClass(item.status)">
                        ${ item.status }
                    </span>
                </td>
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
```

## gov2pagination - Pagination

Pagination controls with page size selector.

### Setup

```php
// In controller
$self->gov2pagination->content();

// Configure pagination
$GLOBALS['vueData']['itemPerPage'] = 50;
$GLOBALS['vueData']['interval'] = [50, 100, 200, 500];
$GLOBALS['vueData']['scrollInterval'] = $this->scrollInterval;
```

### Usage in Template

```twig
{% include('@components/gov2pagination.html') %}
```

### Pagination Data

```javascript
// Vue data structure
data: {
    currentPage: 1,
    itemPerPage: 50,
    totalRecords: 0,
    interval: [50, 100, 200, 500]
}
```

### Page Change Event

```javascript
// Listen to page change
eventBus.$on('pageChange', function(page) {
    this.currentPage = page;
    this.loadData();
});

// Listen to items per page change
eventBus.$on('setItemPerPage', function(count) {
    this.itemPerPage = count;
    this.currentPage = 1;
    this.loadData();
});
```

### Calculate Total Pages

```javascript
computed: {
    totalPages: function() {
        return Math.ceil(this.totalRecords / this.itemPerPage);
    }
}
```

## gov2formfield - Form Fields

Dynamic form field generation from JSON schema.

### Setup

```php
// In controller
$self->gov2formfield->content();

// Set form schema URL
$GLOBALS['vueData']['fieldUrl'] = '/myapp/items/fields';
```

### Field Schema (JSON)

Create `apps/myapp/json/fields.json`:

```json
{
    "fields": [
        {
            "name": "nama",
            "label": "Nama Lengkap",
            "type": "text",
            "required": true,
            "placeholder": "Masukkan nama"
        },
        {
            "name": "email",
            "label": "Email",
            "type": "email",
            "required": true
        },
        {
            "name": "kategori",
            "label": "Kategori",
            "type": "select",
            "required": true,
            "options": [
                {"value": "A", "label": "Kategori A"},
                {"value": "B", "label": "Kategori B"},
                {"value": "C", "label": "Kategori C"}
            ]
        },
        {
            "name": "jumlah",
            "label": "Jumlah",
            "type": "number",
            "default": 0
        },
        {
            "name": "keterangan",
            "label": "Keterangan",
            "type": "textarea",
            "rows": 4
        },
        {
            "name": "status",
            "label": "Status",
            "type": "radio",
            "options": [
                {"value": "active", "label": "Active"},
                {"value": "inactive", "label": "Inactive"}
            ]
        },
        {
            "name": "tags",
            "label": "Tags",
            "type": "checkbox",
            "options": [
                {"value": "tag1", "label": "Tag 1"},
                {"value": "tag2", "label": "Tag 2"},
                {"value": "tag3", "label": "Tag 3"}
            ]
        }
    ]
}
```

### Field Endpoint

```php
// Controller method
function fields () {
    global $doc;
    
    $schema = file_get_contents(__DIR__ . "/json/fields.json");
    $fields = json_decode($schema, true);
    
    return $doc->responseGet($fields);
}
```

### Usage in Template

```twig
{% include('@components/gov2formfield.html') %}
```

### Custom Form with Fields

```twig
<form @submit.prevent="submitForm">
    <div v-for="field in formFields" :key="field.name">
        {# Text input #}
        <div v-if="field.type === 'text' || field.type === 'email'" class="field">
            <label class="label">
                ${ field.label }
                <span v-if="field.required" class="has-text-danger">*</span>
            </label>
            <div class="control">
                <input class="input" 
                       :type="field.type" 
                       v-model="form[field.name]"
                       :required="field.required"
                       :placeholder="field.placeholder">
            </div>
        </div>
        
        {# Select dropdown #}
        <div v-if="field.type === 'select'" class="field">
            <label class="label">
                ${ field.label }
                <span v-if="field.required" class="has-text-danger">*</span>
            </label>
            <div class="control">
                <div class="select">
                    <select v-model="form[field.name]" :required="field.required">
                        <option value="">-- Pilih --</option>
                        <option v-for="opt in field.options" 
                                :value="opt.value">
                            ${ opt.label }
                        </option>
                    </select>
                </div>
            </div>
        </div>
        
        {# Textarea #}
        <div v-if="field.type === 'textarea'" class="field">
            <label class="label">${ field.label }</label>
            <div class="control">
                <textarea class="textarea" 
                          v-model="form[field.name]"
                          :rows="field.rows || 3"></textarea>
            </div>
        </div>
    </div>
    
    <div class="field">
        <div class="control">
            <button type="submit" class="button is-primary">Submit</button>
        </div>
    </div>
</form>
```

## gov2button - Buttons

Standardized button styles and actions.

### Button Styles

```twig
{# Primary button #}
<button class="button is-primary">Primary</button>

{# Success button #}
<button class="button is-success">Success</button>

{# Danger button #}
<button class="button is-danger">Delete</button>

{# Info button #}
<button class="button is-info">Info</button>

{# Warning button #}
<button class="button is-warning">Warning</button>

{# With icon #}
<button class="button is-primary">
    <span class="icon"><i class="fas fa-plus"></i></span>
    <span>Add New</span>
</button>

{# Loading state #}
<button class="button is-primary is-loading">Loading</button>

{# Disabled #}
<button class="button" disabled>Disabled</button>

{# Sizes #}
<button class="button is-small">Small</button>
<button class="button">Normal</button>
<button class="button is-medium">Medium</button>
<button class="button is-large">Large</button>
```

### Vue Integration

```javascript
methods: {
    saveData: function() {
        this.saving = true;
        
        axios.post(this.geturl, this.form)
            .then(response => {
                this.saving = false;
                eventBus.$emit('openNotif', response.data);
            })
            .catch(error => {
                this.saving = false;
                eventBus.$emit('openNotif', {
                    class: 'is-danger',
                    notification: 'Error saving data'
                });
            });
    }
}
```

```twig
<button class="button is-primary" 
        @click="saveData"
        :class="{'is-loading': saving}"
        :disabled="saving">
    <span v-if="!saving">Save</span>
    <span v-else>Saving...</span>
</button>
```

## Creating Custom Components

### Component Structure

```
apps/mycomponent/
├── model/
│   └── mywidget.php         # Component model
├── view/
│   └── mywidget.html        # Component template
├── vue/
│   └── mywidget.vue         # Vue component (optional)
└── xml/
    ├── route.xml            # Component routes
    └── dbTables.xml         # DB config (if needed)
```

### Component Model

```php
<?php namespace App\mycomponent\model;

class mywidget extends \Gov2lib\dsnSource {
    function __construct () {
        $this->templateDir = __DIR__."/../view";
        $path = explode("\\", __CLASS__);
        $this->className = $path[sizeof($path)-1];
        $this->controller = __DIR__."/../".$this->className.".php";
        
        // Setup Vue data
        $GLOBALS['vueData']['widgetData'] = [];
        
        parent::__construct();
    }
    
    function content() {
        global $doc;
        $doc->content("@mycomponent/mywidget.html");
    }
    
    function getData() {
        // Fetch widget data
        return ['data' => 'value'];
    }
}
```

### Component Template

```twig
{# apps/mycomponent/view/mywidget.html #}
<div class="my-widget">
    <h3 class="title is-4">My Widget</h3>
    
    <div v-if="widgetData.length > 0">
        <div v-for="item in widgetData" :key="item.id">
            ${ item.name }
        </div>
    </div>
    <div v-else>
        No data available
    </div>
</div>
```

### Using Custom Component

```php
// Load component
$self->take("mycomponent", "mywidget");

// Call content method
$self->mywidget->content();
```

```twig
{# Include in template #}
{% include('@mycomponent/mywidget.html') %}
```

## Component Communication

### Event Bus

```javascript
// Global event bus — disediakan bundle dist/main.js (mitt + alias API Vue 2)
// TIDAK perlu membuat sendiri; window.eventBus selalu tersedia.

// Emit event
eventBus.$emit('eventName', data);

// Listen to event
eventBus.$on('eventName', function(data) {
    // Handle event
});
```

> Sejak v3.0.1 eventBus = mitt (bukan `new Vue()`), dengan alias `$on/$emit/$off/$once` — kode lama tetap bekerja tanpa perubahan.

### Common Events

| Event | Data | Purpose |
|-------|------|---------|
| `openNotif` | `{class, notification}` | Show notification |
| `refreshTable` | - | Reload table data |
| `pageChange` | `page` | Page changed |
| `setItemPerPage` | `count` | Items per page changed |
| `searchQuery` | `query` | Search executed |

### Component-to-Component

```javascript
// Component A emits
methods: {
    doSomething: function() {
        eventBus.$emit('dataUpdated', this.newData);
    }
}

// Component B listens
created: function() {
    var self = this;
    eventBus.$on('dataUpdated', function(data) {
        self.refreshData();
    });
}
```

## Best Practices

### 1. Load Components Early

```php
// In constructor
function __construct () {
    global $self;
    $self->takeAll("components");
}
```

### 2. Use Event Bus for Communication

```javascript
// Don't access other components directly
// DO use event bus
eventBus.$emit('refresh');
```

### 3. Keep Components Focused

```php
// One responsibility per component
// gov2table -> tables only
// gov2pagination -> pagination only
// gov2notification -> notifications only
```

### 4. Configure via PHP

```php
// Set component data from PHP
$GLOBALS['vueData']['tableUrl'] = '/myapp/items';
$GLOBALS['vueData']['pageSize'] = 50;
```

### 5. Reuse Component Templates

```twig
{# Don't duplicate markup #}
{% include('@components/gov2table.html') %}
```

## Next Steps

- 📡 [API Development](18-API-Reference) - Building APIs
- 🎯 [Vue.js Integration](16-Layout-Guide) - Frontend framework
- 🎨 [Advanced UI Patterns](16-Layout-Guide) - Complex interfaces
- 🔧 [Troubleshooting](09-Troubleshooting) - Common issues

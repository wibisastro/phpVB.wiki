# Templates Guide

Panduan lengkap bekerja dengan Twig templates di phpVB Framework.

## Peran Twig dalam Arsitektur Hybrid

Dalam arsitektur hybrid phpVB, Twig bertanggung jawab untuk **server-side rendering** — yaitu merender kerangka (layout) halaman yang dikirim langsung sebagai HTML ke browser. Ini termasuk header, sidebar, footer, breadcrumb, judul halaman, dan struktur grid.

Vue.js kemudian mengambil alih bagian **konten interaktif** di dalam layout tersebut — tabel data, form, modal, dan notifikasi. Vue mount pada elemen `<div id="app">` yang sudah disiapkan oleh Twig.

```
Twig merender:                    Vue merender:
┌──────────────────────┐         ┌──────────────────────┐
│ <header>             │         │ Tabel data (AJAX)    │
│ <sidebar>            │         │ Form fields          │
│ <breadcrumb>         │   +     │ Modal dialogs        │
│ <div id="app">       │         │ Pagination           │
│   <!-- Vue mount --> │         │ Search & filter      │
│ </div>               │         │ Notifikasi           │
│ <footer>             │         └──────────────────────┘
└──────────────────────┘
```

**Prinsip:** Developer yang hanya menguasai PHP+HTML bisa membuat halaman baru lengkap hanya dengan Twig. Vue.js ditambahkan secara bertahap hanya saat dibutuhkan interaktivitas.

## Template Engine

phpVB menggunakan **Twig 3.20+** sebagai template engine. Twig dipilih karena secure by default (auto-escaping), cepat (di-compile ke PHP), fleksibel (inheritance, includes, macros), syntax yang mudah dibaca, dan feature set yang lengkap.

## Template Structure

### Directory Organization

```
core/template/          # Framework themes (semua berbasis Bootstrap 5)
├── cube/              # Template "cube" (default)
│   ├── cubeLayout.html
│   ├── cubeBody.html
│   ├── cubeHead.html
│   ├── cubeHeader.html
│   ├── cubeSideNav.html
│   ├── cubeFooter.html
│   └── cubeJS.html
└── general/          # Fallback templates

apps/{app}/view/      # App-specific templates
├── body.html         # Optional: custom body layout
├── index.html        # Main content
├── form.html         # Form templates
└── *.html           # Other templates
```

### Template Search Path

Twig mencari templates dalam urutan:

1. `core/template/cube/` (default template)
2. `core/template/general/` (fallback)
3. `apps/{app}/view/` (as `@{app}` namespace)

> **Catatan:** Template dinamai sesuai nama template (misalnya "cube"), bukan nama CSS framework. Semua template berbasis Bootstrap 5. Ke depannya akan ada template lain dengan nama berbeda, tapi semuanya tetap berbasis Bootstrap.

> **Riwayat (v5.1.0, Jul 2026):** Template lama `core/template/bootstrap/` (BS4, incl. varian bs4Skeleton) **dihapus** di rilis v5.1.0 (Redmine gov2 #6118, increment 3a). Halaman yang dulu memakai `b4body.html` (gov2login member/privilege, gov2option controlpanel/option/instansi) kini jatuh ke default cube. Repo garis v5.0.x / eks v2.x (fleet produksi) masih memilikinya.

```twig
{# These are equivalent #}
{% include('cubeHeader.html') %}
{% include('@components/gov2nav.html') %}
```

## Template Inheritance

### Layout Structure

```
cubeLayout.html (base layout)
    └── cubeBody.html (body structure)
            └── @myapp/body.html (app-specific, optional)
                    └── @myapp/index.html (content)
```

### Base Layout (`cubeLayout.html`)

```twig
<!DOCTYPE html>
<html lang="en">
<head>
    {% block head %}
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>{% block title %}phpVB Framework{% endblock %}</title>
    {% endblock %}
</head>
<body>
    {% block header %}{% endblock %}
    
    <div class="container">
        {% block sideNav %}{% endblock %}
        
        <main>
            {% block titleBar %}{% endblock %}
            {% block content %}{% endblock %}
        </main>
    </div>
    
    {% block footer %}{% endblock %}
    {% block js %}{% endblock %}
</body>
</html>
```

### Body Template (`cubeBody.html`)

```twig
{% extends "cubeLayout.html" %}

{% block head %}
    {{ parent() }}
    {% include('cubeHead.html') %}
{% endblock %}

{% block header %}
    {% include('cubeHeader.html') %}
{% endblock %}

{% block sideNav %}
    {% include('cubeSideNav.html') %}
{% endblock %}

{% block titleBar %}
    {% include('cubePageTitle.html') %}
{% endblock %}

{% block content %}
    {% if errors %}
        {% for code, message in errors %}
            <div class="notification is-danger">
                <strong>{{ code }}:</strong> {{ message }}
            </div>
        {% endfor %}
    {% endif %}
    
    {% for item in contents %}
        {% include(item) %}
    {% endfor %}
{% endblock %}

{% block footer %}
    {% include('cubeFooter.html') %}
{% endblock %}

{% block js %}
    {{ parent() }}
    {% include('cubeJS.html') %}
{% endblock %}
```

### App Body Override

```twig
{# apps/myapp/view/body.html #}
{% extends "cubeLayout.html" %}

{% block head %}
    {{ parent() }}
    {% include('cubeHead.html') %}
    
    {# Add custom CSS #}
    <link rel="stylesheet" href="/css/myapp.css">
{% endblock %}

{% block header %}
    {# Custom header #}
    <header class="hero is-primary">
        <div class="hero-body">
            <h1 class="title">My App</h1>
        </div>
    </header>
{% endblock %}

{% block sideNav %}
    {# Skip sidebar for this app #}
{% endblock %}

{% block content %}
    <div class="section">
        {% for item in contents %}
            {% include(item) %}
        {% endfor %}
    </div>
{% endblock %}

{% block js %}
    {{ parent() }}
    <script src="/js/myapp.js"></script>
{% endblock %}
```

### Content Template

```twig
{# apps/myapp/view/index.html #}
<div class="container">
    <h1 class="title">{{ pageTitle }}</h1>
    
    {% if subTitle %}
        <p class="subtitle">{{ subTitle }}</p>
    {% endif %}
    
    <div class="content">
        {# Your content here #}
    </div>
</div>
```

## Template Variables

### Setting Variables from PHP

```php
// Single variable
$doc->body("pageTitle", "My Page");
$doc->body("user", $self->ses->val);

// Multiple variables
$doc->vars([
    'pageTitle' => 'My Page',
    'subTitle' => 'Page subtitle',
    'records' => $data,
    'total' => count($data)
]);
```

### Global Variables

These are always available:

```twig
{{ _SERVER }}           {# PHP $_SERVER #}
{{ _GET }}              {# $_GET parameters #}
{{ _POST }}             {# $_POST data #}
{{ _SESSION }}          {# Session data #}
{{ webroot }}           {# Web root path #}
{{ protocol }}          {# http or https #}
{{ ssonode }}           {# SSO node URL #}
{{ STAGE }}             {# Environment stage #}
{{ pageID }}            {# Current app #}
{{ className }}         {# Current class #}
{{ scriptID }}          {# URL script segment #}
{{ cmdID }}             {# URL command segment #}
{{ SSONODE }}           {# SSO platform node #}
{{ errors }}            {# Error array #}
{{ contents }}          {# Content templates #}
{{ sidebars }}          {# Sidebar templates #}
{{ components }}        {# Vue components #}
{{ vueData }}           {# Vue.js data (JSON) #}
{{ vueCreated }}        {# Vue created() hook #}
{{ vueMethods }}        {# Vue methods #}
```

### Using Variables

```twig
<h1>{{ pageTitle }}</h1>
<p>Welcome, {{ _SESSION.fullname }}</p>
<p>Total records: {{ total }}</p>

{# With default #}
<p>{{ subTitle|default('No subtitle') }}</p>

{# Check if exists #}
{% if user %}
    <p>User: {{ user.fullname }}</p>
{% endif %}
```

## Twig Syntax

### Variables

```twig
{{ variable }}                  {# Output variable #}
{{ variable|upper }}            {# With filter #}
{{ variable|default('N/A') }}   {# With default #}
{{ object.property }}           {# Object property #}
{{ array['key'] }}              {# Array access #}
{{ array[0] }}                  {# Array index #}
```

### Control Structures

#### If Statement

```twig
{% if condition %}
    <p>True</p>
{% elseif other_condition %}
    <p>Other</p>
{% else %}
    <p>False</p>
{% endif %}
```

```twig
{# Examples #}
{% if user.role == 'admin' %}
    <button>Admin Panel</button>
{% endif %}

{% if total > 0 %}
    <p>Found {{ total }} records</p>
{% else %}
    <p>No records found</p>
{% endif %}

{% if user and user.status == 'active' %}
    <p>Welcome {{ user.fullname }}</p>
{% endif %}
```

#### For Loop

```twig
{% for item in items %}
    <li>{{ item.nama }}</li>
{% else %}
    <li>No items found</li>
{% endfor %}
```

```twig
{# With index #}
{% for key, value in array %}
    <li>{{ key }}: {{ value }}</li>
{% endfor %}

{# Loop variables #}
{% for item in items %}
    <tr class="{{ loop.index is odd ? 'odd' : 'even' }}">
        <td>{{ loop.index }}</td>
        <td>{{ item.nama }}</td>
    </tr>
{% endfor %}

{# Loop variables available:
   loop.index     - current iteration (1-indexed)
   loop.index0    - current iteration (0-indexed)
   loop.revindex  - iterations from end (1-indexed)
   loop.revindex0 - iterations from end (0-indexed)
   loop.first     - true if first iteration
   loop.last      - true if last iteration
   loop.length    - total items
   loop.parent    - parent context
#}
```

### Filters

```twig
{{ variable|upper }}              {# UPPERCASE #}
{{ variable|lower }}              {# lowercase #}
{{ variable|title }}              {# Title Case #}
{{ variable|capitalize }}         {# Capitalize first #}
{{ text|striptags }}              {# Remove HTML tags #}
{{ html|raw }}                    {# Output unescaped HTML #}
{{ date|date('Y-m-d') }}          {# Format date #}
{{ number|number_format(2) }}     {# Format number #}
{{ array|length }}                {# Array/string length #}
{{ array|join(', ') }}            {# Join array #}
{{ string|slice(0, 100) }}        {# Substring #}
{{ variable|default('N/A') }}     {# Default value #}
{{ text|truncate(100) }}          {# Truncate #}
{{ array|first }}                 {# First element #}
{{ array|last }}                  {# Last element #}
{{ array|reverse }}               {# Reverse array #}
{{ array|sort }}                  {# Sort array #}
```

```twig
{# Examples #}
<h1>{{ pageTitle|upper }}</h1>
<p>{{ description|truncate(200) }}</p>
<p>Created: {{ created_at|date('d/m/Y H:i') }}</p>
<p>Price: Rp {{ price|number_format(0, ',', '.') }}</p>

{# Chain filters #}
{{ text|striptags|truncate(100)|upper }}
```

### Functions

```twig
{{ dump(variable) }}              {# Debug dump #}
{{ range(1, 10) }}                {# Generate range #}
{{ cycle(['odd', 'even']) }}      {# Cycle values #}
{{ random(array) }}               {# Random element #}
{{ attribute(object, 'method') }} {# Dynamic attribute #}
```

### Tests

```twig
{% if variable is defined %}...{% endif %}
{% if variable is null %}...{% endif %}
{% if variable is empty %}...{% endif %}
{% if variable is even %}...{% endif %}
{% if variable is odd %}...{% endif %}
{% if variable is iterable %}...{% endif %}
{% if variable is same as(other) %}...{% endif %}
```

### Comments

```twig
{# Single line comment #}

{#
   Multi-line
   comment
#}
```

## Template Includes

### Basic Include

```twig
{% include 'partial.html' %}
{% include '@components/nav.html' %}
```

### Include with Variables

```twig
{% include 'user.html' with {'user': current_user} %}
{% include 'item.html' with {'item': record} only %}
```

### Conditional Include

```twig
{% include user.enabled ? 'active.html' : 'inactive.html' %}
```

### Include from Array

```twig
{% for template in contents %}
    {% include(template) %}
{% endfor %}
```

## Working with Components

### Loading Components

```php
// In controller
$self->takeAll("components");
$self->take("components", "gov2nav", "setDefaultNav");
```

### Using Components

```twig
{# Navigation #}
{% include('@components/gov2nav.html') %}

{# Notification system #}
{% include('@components/gov2notification.html') %}

{# Search box #}
{% include('@components/gov2search.html') %}

{# Data table #}
{% include('@components/gov2table.html') %}

{# Pagination #}
{% include('@components/gov2pagination.html') %}

{# Form fields #}
{% include('@components/gov2formfield.html') %}

{# Buttons #}
{% include('@components/gov2button.html') %}
```

## Vue.js Integration

> **v5.1.1 (#6118 3b):** Vue 3 dimuat dari bundle `dist/main.js`; mount memakai `phpvb.createPageApp()` — pengganti drop-in `new Vue({el:'#app'})`. Data bridge `vueData/vueMethods/vueCreated` TIDAK berubah. Lihat [Frontend Build](23-Frontend-Build).

### Delimiter Configuration

Twig uses `{{ }}`, Vue.js juga. Untuk menghindari konflik:

```javascript
var app = phpvb.createPageApp({
    el: '#app',
    delimiters: ['${', '}']  // Change Vue delimiters
});
```

### PHP to Vue Data

```php
// In model or controller
$GLOBALS['vueData']['records'] = [];
$GLOBALS['vueData']['geturl'] = '/myapp/items';
$GLOBALS['vueData']['loading'] = false;

$GLOBALS['vueCreated'] .= '
    this.loadData();
    eventBus.$on("refresh", this.loadData);
';

$GLOBALS['vueMethods'] .= '
    loadData: function() {
        this.loading = true;
        axios.get(this.geturl + "/browse/1")
            .then(response => {
                this.records = response.data;
                this.loading = false;
            });
    },
';
```

### In Template

```twig
<div id="app" v-cloak>
    <div v-if="loading">Loading...</div>
    
    <table v-else>
        <tr v-for="item in records" :key="item.id">
            <td>${ item.id }</td>
            <td>${ item.nama }</td>
            <td>
                <button @click="editItem(item)">Edit</button>
            </td>
        </tr>
    </table>
</div>

<script>
var app = phpvb.createPageApp({
    el: '#app',
    delimiters: ['${', '}'],
    data: function() { return {{ vueData|raw }} },
    created: function() {
        {{ vueCreated|raw }}
    },
    methods: {
        editItem: function(item) {
            // Edit logic
        },
        {{ vueMethods|raw }}
    }
});
</script>
```

## Macros (Reusable Blocks)

### Define Macro

```twig
{# macros/forms.html #}
{% macro input(name, label, type='text', required=false) %}
    <div class="field">
        <label class="label">
            {{ label }}
            {% if required %}<span class="has-text-danger">*</span>{% endif %}
        </label>
        <div class="control">
            <input type="{{ type }}" 
                   name="{{ name }}" 
                   class="input"
                   {% if required %}required{% endif %}>
        </div>
    </div>
{% endmacro %}

{% macro select(name, label, options, required=false) %}
    <div class="field">
        <label class="label">
            {{ label }}
            {% if required %}<span class="has-text-danger">*</span>{% endif %}
        </label>
        <div class="control">
            <div class="select">
                <select name="{{ name }}" {% if required %}required{% endif %}>
                    {% for value, text in options %}
                        <option value="{{ value }}">{{ text }}</option>
                    {% endfor %}
                </select>
            </div>
        </div>
    </div>
{% endmacro %}
```

### Use Macro

```twig
{% import 'macros/forms.html' as forms %}

<form>
    {{ forms.input('nama', 'Nama Lengkap', required=true) }}
    {{ forms.input('email', 'Email', type='email', required=true) }}
    {{ forms.select('kategori', 'Kategori', {
        'A': 'Kategori A',
        'B': 'Kategori B',
        'C': 'Kategori C'
    }, required=true) }}
</form>
```

## Template Patterns

### Pattern 1: List Page

```twig
<div class="container">
    <h1 class="title">{{ pageTitle }}</h1>
    
    <div class="level">
        <div class="level-left">
            <button class="button is-primary" @click="addNew">
                <span class="icon"><i class="fas fa-plus"></i></span>
                <span>Add New</span>
            </button>
        </div>
        <div class="level-right">
            <div class="field has-addons">
                <div class="control">
                    <input class="input" type="text" v-model="search" placeholder="Search...">
                </div>
                <div class="control">
                    <button class="button" @click="doSearch">Search</button>
                </div>
            </div>
        </div>
    </div>
    
    <table class="table is-fullwidth is-striped">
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
                <td>
                    <span class="tag" :class="item.status == 'active' ? 'is-success' : 'is-danger'">
                        ${ item.status }
                    </span>
                </td>
                <td>
                    <button class="button is-small" @click="editItem(item)">Edit</button>
                    <button class="button is-small is-danger" @click="deleteItem(item.id)">Delete</button>
                </td>
            </tr>
        </tbody>
    </table>
    
    {% include('@components/gov2pagination.html') %}
</div>
```

### Pattern 2: Form Page

```twig
<div class="container">
    <h1 class="title">{{ pageTitle }}</h1>
    
    <div class="box">
        <form @submit.prevent="submitForm">
            <div class="field">
                <label class="label">Nama *</label>
                <div class="control">
                    <input class="input" 
                           type="text" 
                           v-model="form.nama" 
                           required>
                </div>
                <p class="help is-danger" v-if="errors.nama">${ errors.nama }</p>
            </div>
            
            <div class="field">
                <label class="label">Email *</label>
                <div class="control">
                    <input class="input" 
                           type="email" 
                           v-model="form.email" 
                           required>
                </div>
                <p class="help is-danger" v-if="errors.email">${ errors.email }</p>
            </div>
            
            <div class="field">
                <label class="label">Kategori</label>
                <div class="control">
                    <div class="select">
                        <select v-model="form.kategori">
                            <option value="">-- Pilih --</option>
                            <option value="A">Kategori A</option>
                            <option value="B">Kategori B</option>
                        </select>
                    </div>
                </div>
            </div>
            
            <div class="field is-grouped">
                <div class="control">
                    <button type="submit" class="button is-primary" :disabled="submitting">
                        <span v-if="!submitting">Submit</span>
                        <span v-else>Saving...</span>
                    </button>
                </div>
                <div class="control">
                    <button type="button" class="button" @click="cancel">Cancel</button>
                </div>
            </div>
        </form>
    </div>
</div>
```

### Pattern 3: Detail Page

```twig
<div class="container">
    <nav class="breadcrumb">
        <ul>
            <li><a href="/myapp">Home</a></li>
            <li><a href="/myapp/items">Items</a></li>
            <li class="is-active"><a>Detail</a></li>
        </ul>
    </nav>
    
    <h1 class="title">{{ item.nama }}</h1>
    
    <div class="columns">
        <div class="column is-two-thirds">
            <div class="box">
                <h2 class="subtitle">Detail Information</h2>
                
                <table class="table is-fullwidth">
                    <tr>
                        <th width="30%">ID</th>
                        <td>{{ item.id }}</td>
                    </tr>
                    <tr>
                        <th>Nama</th>
                        <td>{{ item.nama }}</td>
                    </tr>
                    <tr>
                        <th>Email</th>
                        <td>{{ item.email }}</td>
                    </tr>
                    <tr>
                        <th>Status</th>
                        <td>
                            <span class="tag {{ item.status == 'active' ? 'is-success' : 'is-danger' }}">
                                {{ item.status }}
                            </span>
                        </td>
                    </tr>
                    <tr>
                        <th>Created</th>
                        <td>{{ item.created_at|date('d/m/Y H:i') }}</td>
                    </tr>
                </table>
                
                <div class="buttons">
                    <a href="/myapp/items/edit/{{ item.id }}" class="button is-primary">Edit</a>
                    <button class="button is-danger" onclick="deleteItem({{ item.id }})">Delete</button>
                </div>
            </div>
        </div>
        
        <div class="column">
            <div class="box">
                <h3 class="subtitle">Related Information</h3>
                {# Sidebar content #}
            </div>
        </div>
    </div>
</div>
```

## Debugging Templates

### Debug Mode

Set in `core/init/template.php`:

```php
$twig = new \Twig\Environment($loader, [
    'cache' => false,
    'debug' => true,
    'auto_reload' => true
]);
```

### Dump Variables

```twig
{{ dump(variable) }}
{{ dump() }}  {# Dump all variables #}
```

### Debug Extension

```php
$twig->addExtension(new \Twig\Extension\DebugExtension());
```

## Best Practices

### 1. Use Inheritance

```twig
{# Bad #}
<html>
<head>...</head>
<body>...</body>
</html>

{# Good #}
{% extends "cubeLayout.html" %}
{% block content %}...{% endblock %}
```

### 2. Escape Output

```twig
{# Auto-escaped by default #}
{{ user_input }}

{# Only use |raw when necessary #}
{{ trusted_html|raw }}
```

### 3. Component Reuse

```twig
{# Bad - Duplicate code #}
<div class="notification">...</div>

{# Good - Use component #}
{% include('@components/gov2notification.html') %}
```

### 4. Organize Templates

```
view/
├── layouts/
│   └── custom.html
├── partials/
│   ├── header.html
│   └── footer.html
├── forms/
│   └── item-form.html
└── pages/
    ├── index.html
    └── detail.html
```

### 5. Use Macros for Forms

```twig
{% import 'macros/forms.html' as forms %}
{{ forms.input('nama', 'Nama', required=true) }}
```

## Next Steps

- 🗄️ [Database Guide](06-Database) - Working with data
- 🔐 [Authentication](07-Authentication) - User auth
- 🧩 [Components](08-Components) - UI components
- 🎯 [Vue.js Integration](08-Components) - Frontend framework

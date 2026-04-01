# 19. Quick Reference

Cheat sheet pola-pola umum phpVB — template, database, auth, response, dan perintah server.

## Common Patterns

### Membuat App Baru

```bash
mkdir -p apps/myapp/{model,view,xml,json,vue}
```

### Model Template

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

### Controller Template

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

### Route Template

```xml
<route>
    <method>GET</method>
    <uri>/myapp/{cmd}[/{id}]</uri>
    <handler>myapp\model\index</handler>
</route>
```

---

## Database Operations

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

// CRUD methods via crudModel
$id     = $self->doAdd($data);
$record = $self->doRead($id);
$self->doUpdate($data);
$self->doDel($id);
```

---

## Authentication

```php
// Authenticate user
$self->ses->authenticate('member');

// Authorize resource access
$self->ses->authorize($resource_id, 'table', 'role', $level);

// Session data
$account_id = $self->ses->val['account_id'];
$role       = $self->ses->val['userRole'];
```

---

## Template Variables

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

---

## Responses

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

---

## Command Reference

### Composer

```bash
composer install    # Install dependencies
composer update     # Update dependencies
composer show       # Check installed packages
```

### MySQL

```bash
mysql -u user -p database                        # Connect
mysql -u user -p database < schema.sql           # Import schema
mysqldump -u user -p database > backup.sql       # Export
```

### Apache

```bash
sudo a2enmod rewrite                # Enable mod_rewrite
sudo systemctl restart apache2      # Restart Apache
apache2ctl -t                       # Check configuration
tail -f /var/log/apache2/error.log  # View error log
```

### File Permissions

```bash
chmod -R 755 public/
chmod -R 775 apps/
chown -R www-data:www-data /path/to/phpVB
```

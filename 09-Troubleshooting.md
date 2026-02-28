# Troubleshooting Guide

Panduan mengatasi masalah umum di phpVB Framework.

## Common Issues

### Installation Issues

#### 1. Composer Install Failed

**Problem:**
```
Fatal error: Composer detected issues in your platform
```

**Solution:**
```bash
# Update Composer
composer self-update

# Clear cache
composer clear-cache

# Install with ignore platform reqs (not recommended for production)
composer install --ignore-platform-reqs

# Or update composer.json platform requirement
{
    "config": {
        "platform": {
            "php": "8.4"
        }
    }
}
```

#### 2. Vendor Directory Missing

**Problem:**
```
Fatal error: require_once(): Failed opening required 'vendor/autoload.php'
```

**Solution:**
```bash
# Run composer install
composer install

# If composer.lock missing
composer update
```

### Routing Issues

#### 1. 404 on All Routes

**Problem:**
All routes return 404 Not Found.

**Solution:**

Check Apache mod_rewrite:
```bash
# Enable mod_rewrite
sudo a2enmod rewrite
sudo systemctl restart apache2
```

Check .htaccess exists in public/:
```apache
RewriteEngine on
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.+)$ index.php/ [NC,L]
```

Check Apache AllowOverride:
```apache
<Directory /path/to/phpVB/public>
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
```

#### 2. Route Not Found

**Problem:**
```
Gov2lib\Exceptions\NotFoundException: Route not found
// atau (legacy):
Exception: RouteNotFound
```

**Solution:**

Check route definition in `apps/{app}/xml/route.xml`:
```xml
<route>
    <method>GET</method>
    <uri>/myapp/items</uri>
    <handler>myapp\model\items</handler>
</route>
```

Check handler class exists:
```php
// apps/myapp/model/items.php must exist
<?php namespace App\myapp\model;
class items extends \Gov2lib\crudModel { }
```

Check FastRoute syntax:
```xml
{# Correct #}
<uri>/myapp/{cmd}[/{id}]</uri>

{# Wrong - use square brackets for optional #}
<uri>/myapp/{cmd}/{id?}</uri>
```

#### 3. Method Not Allowed

**Problem:**
```
Gov2lib\Exceptions\HttpException: Method not allowed (405)
// atau (legacy):
Exception: MethodNotAllowed
```

**Solution:**

Check HTTP method matches route:
```xml
{# Route definition #}
<method>POST</method>

{# Request must be POST #}
<form method="POST">...</form>
```

For AJAX requests:
```javascript
// Match method with route
axios.post('/myapp/items', data);  // For POST route
axios.get('/myapp/items/browse/1'); // For GET route
```

### Database Issues

#### 1. Database Connection Failed

**Problem:**
```
MeekroDBException: Unable to connect to MySQL
```

**Solution:**

Check DSN configuration in `apps/{app}/xml/dsnSource.{stage}.xml`:
```xml
<dsn>
    <n>master</n>
    <host>localhost</host>
    <user>correct_username</user>
    <pass>correct_password</pass>
    <db>correct_database</db>
    <port>3306</port>
</dsn>
```

Test connection manually:
```bash
mysql -u username -p -h localhost database_name
```

Check MySQL is running:
```bash
sudo systemctl status mysql
# or
sudo systemctl status mariadb
```

Check firewall:
```bash
sudo ufw allow 3306/tcp
```

#### 2. Table Not Found

**Problem:**
```
MeekroDBException: Table 'database.table_name' doesn't exist
```

**Solution:**

Check table mapping in `apps/{app}/xml/dbTables.xml`:
```xml
<table name="items">actual_table_name</table>
```

Check table exists:
```sql
SHOW TABLES LIKE 'actual_table_name';
```

Create table if missing:
```sql
-- Check schema in core/scripts/ or documentation
CREATE TABLE items ( ... );
```

#### 3. Query Syntax Error

**Problem:**
```
MeekroDBException: You have an error in your SQL syntax
```

**Solution:**

Check placeholder usage:
```php
// Correct
DB::query("SELECT * FROM %b WHERE id=%i", $table, $id);

// Wrong - missing placeholder
DB::query("SELECT * FROM $table WHERE id=$id");

// Wrong - wrong placeholder type
DB::query("SELECT * FROM %s WHERE id=%s", $table, $id);
// Should be: %b for table, %i for integer
```

Enable query logging:
```php
// In model
DB::$error_handler = false; // Show detailed errors
DB::$throw_exception_on_error = true;
```

### Authentication Issues

#### 1. Not Logged In / Session Lost

**Problem:**
User logged in but session lost after page reload.

**Solution:**

Check cookie settings:
```php
// In public/index.php
session_start([
    'cookie_lifetime' => 86400,  // 24 hours
    'cookie_path' => '/',
    'cookie_domain' => '',
    'cookie_secure' => false,    // true for HTTPS only
    'cookie_httponly' => true,
    'cookie_samesite' => 'Lax'
]);
```

Check JWT key in `core/config/index.php`:
```php
$publickey = "c65ca73ce4c38dcec21151aa64f1590c";
// Must be same across all stages
```

Check cookie domain:
```bash
# Open browser DevTools -> Application -> Cookies
# Check Gov2Session cookie exists and domain is correct
```

#### 2. Unauthorized Error

**Problem:**
```
Gov2lib\Exceptions\AuthorizationException: Insufficient role
// atau (legacy):
Exception: Unauthorized:Insufficient role
```

**Solution:**

Check user role:
```php
// In controller
var_dump($self->ses->val['userRole']);
// Should be: guest, member, admin, or webmaster
```

Check required role:
```php
// Make sure required role matches user's role
$self->ses->authenticate('member'); // Requires member or higher
```

Update user role if needed:
```sql
UPDATE member SET role='member' WHERE id=123;
```

Check superuser configuration:
```xml
<!-- apps/{app}/xml/superuser.xml -->
<role name="webmaster">
    <account_id>123</account_id>
</role>
```

#### 3. Token Invalid

**Problem:**
```
Exception: ErrToken:Invalid JWT token
```

**Solution:**

Check token structure:
```php
// Decode token manually
$token = $_COOKIE['Gov2Session'];
$decoded = \Firebase\JWT\JWT::decode($token, new \Firebase\JWT\Key($publickey, 'HS256'));
var_dump($decoded);
```

Clear and recreate session:
```php
// Logout and login again
$self->ses->sesReset();
// Then login again
```

### Template Issues

#### 1. Template Not Found

**Problem:**
```
Twig\Error\LoaderError: Unable to find template "mytemplate.html"
```

**Solution:**

Check file exists:
```bash
ls apps/myapp/view/mytemplate.html
```

Check template name in code:
```php
// Correct
$self->content("mytemplate.html");
$self->content("@myapp/mytemplate.html");

// Wrong - don't include full path
$self->content("apps/myapp/view/mytemplate.html");
```

Check Twig namespace:
```php
// For app-specific templates, use @namespace
{% include('@myapp/mytemplate.html') %}

// For core templates, no namespace
{% include('bulmaLayout.html') %}
```

#### 2. Variable Undefined

**Problem:**
```
Twig notices: Variable "pageTitle" does not exist
```

**Solution:**

Set variable in controller:
```php
// Must set before render
$doc->body("pageTitle", "My Page");
```

Check variable name matches:
```php
// PHP
$doc->body("pageTitle", "value");

// Twig
{{ pageTitle }}  {# Correct #}
{{ pagetitle }}  {# Wrong - case sensitive #}
```

Use default filter:
```twig
{{ pageTitle|default('Default Title') }}
```

#### 3. Vue Delimiter Conflict

**Problem:**
Twig and Vue both use `{{ }}`, causing conflicts.

**Solution:**

Change Vue delimiters:
```javascript
var app = new Vue({
    el: '#app',
    delimiters: ['${', '}']  // Use ${ } for Vue
});
```

Then in template:
```twig
{{ pageTitle }}     {# Twig - server side #}
${ vueVariable }    {# Vue - client side #}
```

### Vue.js Issues

#### 1. Vue App Not Working

**Problem:**
Vue app doesn't initialize or data doesn't bind.

**Solution:**

Check Vue is loaded:
```html
<!-- In template -->
<script src="https://cdn.jsdelivr.net/npm/vue@2.6.14/dist/vue.js"></script>
```

Check app element exists:
```javascript
var app = new Vue({
    el: '#app'  // Must match <div id="app">
});
```

Check v-cloak:
```css
[v-cloak] {
    display: none;
}
```

```html
<div id="app" v-cloak>
    <!-- Content -->
</div>
```

#### 2. Event Bus Not Working

**Problem:**
Events not triggering between components.

**Solution:**

Check event bus is defined:
```javascript
// Must be before Vue apps
var eventBus = new Vue();
```

Check event names match:
```javascript
// Emit
eventBus.$emit('refreshTable');

// Listen - must be exact same name
eventBus.$on('refreshTable', function() { });
```

Check listener is registered:
```javascript
// Register in created() hook
created: function() {
    var self = this;
    eventBus.$on('refresh', function() {
        self.loadData();
    });
}
```

### Performance Issues

#### 1. Slow Page Load

**Problem:**
Pages take long time to load.

**Solution:**

Enable Twig cache:
```php
// core/init/template.php
$twig = new \Twig\Environment($loader, [
    'cache' => __DIR__.'/../../cache/twig',
    'auto_reload' => false  // Set false in production
]);
```

Add database indexes:
```sql
CREATE INDEX idx_status ON items(status);
CREATE INDEX idx_created_at ON items(created_at);
```

Use pagination:
```php
// Always limit results
$scrolled = $this->scroll($page);
DB::query("SELECT * FROM %b LIMIT $scrolled", $table);
```

Optimize queries:
```sql
-- Use EXPLAIN to check query performance
EXPLAIN SELECT * FROM items WHERE status='active';

-- Add covering indexes
CREATE INDEX idx_status_created ON items(status, created_at);
```

#### 2. Too Many Database Queries

**Problem:**
Page makes hundreds of queries (N+1 problem).

**Solution:**

Use JOINs instead of separate queries:
```php
// Bad - N+1 queries
$items = DB::query("SELECT * FROM items");
foreach ($items as $item) {
    $category = DB::queryFirstRow("SELECT * FROM categories WHERE id=%i", $item['category_id']);
}

// Good - single query with JOIN
$items = DB::query("
    SELECT i.*, c.name as category_name
    FROM items i
    LEFT JOIN categories c ON i.category_id = c.id
");
```

Cache expensive queries:
```php
// Cache in session or file
if (isset($_SESSION['categories'])) {
    $categories = $_SESSION['categories'];
} else {
    $categories = DB::query("SELECT * FROM categories");
    $_SESSION['categories'] = $categories;
}
```

### Error Logging

#### Enable Error Logging

```php
// public/index.php
ini_set('display_errors', 1);
ini_set('display_startup_errors', 1);
error_reporting(E_ALL);

// Or via .htaccess
php_value display_errors 1
```

#### Check Error Logs

```bash
# Apache error log
tail -f /var/log/apache2/error.log

# PHP error log
tail -f /var/log/php/error.log

# Application log
tail -f /path/to/phpVB/logs/error.log
```

#### Custom Error Logging

```php
// Modern (v5.0.2+): ExceptionHandler otomatis menangani semua exception
// Terdaftar di Application::boot() via Gov2lib\Http\ExceptionHandler
// - HttpException (dan turunannya) → JSON response dengan HTTP status code
// - ValidationException → 422 dengan field errors
// - Exception lainnya → 500 Internal Server Error (detail hanya di dev mode)

// Manual error handling di model:
try {
    $result = DB::query($query);
} catch (\Gov2lib\Exceptions\DatabaseException $e) {
    // Typed exception (v5.0.1+)
    error_log("DB Error: " . $e->getMessage());
    throw $e; // ExceptionHandler akan render response
} catch (\Exception $e) {
    // Legacy fallback
    error_log("Error in " . __METHOD__ . ": " . $e->getMessage());
    throw $e;
}
```

## Debug Mode

### Enable Debug Mode

```php
// core/config/index.php
// Add ?error=all to URL for debugging
if (isset($_GET['error'])) {
    switch($_GET['error']) {
        case 'all':
            error_reporting(E_ALL);
            ini_set('display_errors', 1);
            break;
        case 'warning':
            error_reporting(E_ALL & ~E_NOTICE);
            ini_set('display_errors', 1);
            break;
    }
}
```

### Twig Debug

```php
// core/init/template.php
$twig = new \Twig\Environment($loader, [
    'debug' => true
]);
$twig->addExtension(new \Twig\Extension\DebugExtension());
```

```twig
{# In template #}
{{ dump(variable) }}
{{ dump() }}  {# Dump all variables #}
```

### SQL Query Logging

```php
// In model
DB::$success_handler = function($params) {
    error_log("Query: " . $params['query']);
};

DB::$error_handler = function($params) {
    error_log("Error: " . $params['error']);
    error_log("Query: " . $params['query']);
};
```

## Getting Help

### Check Documentation

1. [Quick Start](02-Quick-Start.md)
2. [Architecture](03-Architecture.md)
3. [MVC Guide](04-MVC-Guide.md)
4. [Templates](05-Templates.md)
5. [Database](06-Database.md)
6. [Authentication](07-Authentication.md)
7. [Components](08-Components.md)

### Debug Checklist

- [ ] Check Apache/PHP error logs
- [ ] Enable error reporting (`?error=all`)
- [ ] Check route definitions
- [ ] Check database connection
- [ ] Check file permissions
- [ ] Check .htaccess configuration
- [ ] Clear Twig cache
- [ ] Check browser console for JS errors
- [ ] Check Network tab for failed requests
- [ ] Verify JWT token is valid

### Common Commands

```bash
# Check PHP version
php -v

# Check Apache modules
apache2ctl -M | grep rewrite

# Check MySQL connection
mysql -u user -p -h localhost database

# Check file permissions
ls -la apps/
ls -la public/

# Clear cache
rm -rf cache/twig/*

# Restart services
sudo systemctl restart apache2
sudo systemctl restart mysql
```

## Best Practices

### Development

1. **Use local stage** with error reporting enabled
2. **Enable Twig debug** during development
3. **Use browser DevTools** for frontend debugging
4. **Check error logs** regularly
5. **Use version control** (Git) for changes

### Production

1. **Disable error display**
2. **Enable Twig cache**
3. **Use production stage** config
4. **Monitor error logs**
5. **Use HTTPS**
6. **Set secure cookie** flags
7. **Regular backups**

### Security

1. **Never commit** credentials to Git
2. **Use environment-specific** configs
3. **Validate all input**
4. **Use prepared statements** (MeekroDB does this)
5. **Escape output** (Twig does this)
6. **Keep dependencies updated**

## Next Steps

- 📚 [Complete Documentation Index](00-Documentation-Index)
- 🔧 [Configuration Guide](06-Config-Complete)
- 📡 [API Development](09-API-Development)
- 🎯 [Advanced Patterns](10-Advanced-Patterns)

# Database Guide

Panduan lengkap bekerja dengan database di phpVB Framework.

## Database Layer

phpVB menggunakan **MeekroDB 2.5.1** sebagai database abstraction layer utama. Sejak v2.0.2, tersedia **DatabaseInterface** contract yang memungkinkan penggantian implementasi database (MeekroDB, PDO, Supabase, dll).

### Tiga Tier Datasource

phpVB mendukung **3 tier penggunaan** yang dipilih per-app (Redmine gov2 #6085) — panduan lengkap di **[21-Data-Tiers](21-Data-Tiers)**:

| Tier | Cara akses | Sumber data | Driver | Status |
|------|-----------|-------------|--------|--------|
| **1 — FILE** (statis) | Baca file lokal | `Gov2lib\fileSource` (json/xml/md/txt/csv/kml/sql) + `options.xml` | — | ✅ v2.0.3 |
| **2 — SQL** | Koneksi database langsung | CRUD via MeekroDB — `MeekroAdapter` (halaman ini) | `meekro` | ✅ Produksi (adapter v2.0.4) |
| **3 — REST** | HTTP API | CRUD via PostgREST — `SupabaseAdapter` | `supabase` | ✅ v2.0.5 (seleksi via config v2.0.6) |

> Taksonomi tier generik (cara akses); nilai `<driver>` spesifik produk — konvensi penamaan lengkap di [21-Data-Tiers](21-Data-Tiers).

Deklarasi tier per-app: **tanpa** `dsnSource.{stage}.xml` = tier 1; entri DSN tanpa `<driver>` (atau `meekro`) = tier 2; `<driver>supabase</driver>` = tier 3. Sejak v2.0.6, ganti tier **tidak butuh perubahan kode model** — method CRUD `crudModel` driver-branch otomatis.

### fileSource — Datasource File (Tier Statis, v2.0.3)

Pembacaan file data lokal per-app yang path-safe dan sadar multi-tenant:

```php
$files = \Gov2lib\fileSource::forApp($pageID);   // root: apps/{pageID}

$info = $files->resolve('csv', 'sample');
// ['path','name','format','content'] — null jika gagal (lihat $files->lastError)

$info = $files->read('json', 'crud');
// + ['data'] — json→array assoc, csv→['headers','rows'], xml/kml→SimpleXMLElement
```

- File dicari di `apps/{app}/{format}/{nama}.{format}`, dengan chain multi-tenant `{format}/{tenant}/{nama}.{format}` dicoba lebih dulu (resolusi tenant sama dengan `body('readMD')`, dipusatkan di `fileSource::tenant()`)
- Allowlist format + nama `^[a-zA-Z0-9_-]+$` + containment check `realpath`
- Size cap per format: `$config->fileSource->maxFileSize->{format|default}` (fallback key lama `$config->viewer->maxFileSize`, default 1 MiB)
- Contoh pemakaian lengkap: `apps/home/model/viewer.php` (route `/home/viewer/{format}/{file}`)

### Why MeekroDB?

- ✅ Simple dan lightweight
- ✅ Prepared statements otomatis
- ✅ SQL injection protection
- ✅ Clean syntax
- ✅ Transaction support
- ✅ Error handling

### DatabaseInterface (v2.0.2)

Contract untuk abstraksi database, memungkinkan swapping backend:

```php
use Gov2lib\Contracts\DatabaseInterface;

// Interface mendefinisikan semua operasi database:
// query(), queryFirstRow(), queryFirstField(), queryFirstColumn()
// insert(), update(), delete(), count(), columnList()
// startTransaction(), commit(), rollback()
```

### Adapter & Repository (v2.0.4–v2.0.6)

Implementasi `DatabaseInterface` + kontrak row-level lintas-tier:

| Class | Peran |
|-------|-------|
| `Gov2lib\Database\MeekroAdapter` | Bungkus facade `\DB::` — SQL penuh (tier 2) |
| `Gov2lib\Database\SupabaseAdapter` | PostgREST via Guzzle — CRUD REST; raw query/transaksi melempar `UnsupportedDriverOperationException` (tier 3) |
| `Gov2lib\Contracts\CrudRepositoryInterface` | Kontrak **wajib semua driver**: add/read/update/delete/browse/count/columns |
| `Gov2lib\Database\MeekroCrudRepository` / `SupabaseCrudRepository` | Implementasi repository per driver |

Akses dari model (subclass `dsnSource`): **`$this->db()`** (adapter sesuai `<driver>` DSN) dan **`$this->repo()`** (repository row-level — dianjurkan untuk kode baru). Method CRUD `crudModel` sudah driver-branch otomatis; `\DB::` legacy di kode lama tetap jalan apa adanya (migrasi organik). Detail dan format DSN: [21-Data-Tiers](21-Data-Tiers).

Sejak v2.0.6, `db.class.php` (MeekroDB) di-require **lazy** hanya dari jalur meekro — tier 1 & 3 bisa jalan di PHP tanpa ekstensi mysqli.

### DatabaseConfig (v2.0.2)

Value object immutable untuk konfigurasi database:

```php
use Gov2lib\Config\DatabaseConfig;

// Dari .env
$dbConfig = DatabaseConfig::fromEnv();

// Dari XML DSN (backward compatible)
$dbConfig = DatabaseConfig::fromXml($xmlFile, $dsnName);

// Dari array
$dbConfig = DatabaseConfig::fromArray([
    'host' => 'localhost',
    'user' => 'root',
    'password' => '',
    'database' => 'phpvb',
    'port' => 3306,
    'driver' => 'mysql',
]);

// Generate PDO DSN (mysql, pgsql, sqlite, sqlsrv)
$dsn = $dbConfig->toDsn();

// Apply ke MeekroDB (backward compat)
$dbConfig->applyToMeekroDB();
```

## Configuration

### DSN Configuration

Database credentials bisa disimpan di `.env` (v2.0.2) atau XML (legacy):

**Modern (.env) — v2.0.2:**

```env
DB_HOST=localhost
DB_USER=db_user
DB_PASSWORD=db_password
DB_DATABASE=database_name
DB_PORT=3306
DB_DRIVER=mysql
```

```php
// Load dari .env
$dbConfig = \Gov2lib\Config\DatabaseConfig::fromEnv();
$dbConfig->applyToMeekroDB();
```

**Legacy (XML) — tetap didukung:**

Database credentials disimpan di `apps/{app}/xml/dsnSource.{stage}.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<list>
    <dsn>
        <n>master</n>
        <host>localhost</host>
        <user>db_user</user>
        <pass>db_password</pass>
        <db>database_name</db>
        <port>3306</port>
    </dsn>
    
    <dsn>
        <n>secondary</n>
        <host>remote-server.com</host>
        <user>remote_user</user>
        <pass>remote_pass</pass>
        <db>remote_db</db>
        <port>3306</port>
    </dsn>
</list>
```

### Share Configuration

Apps dapat share DSN config dari app lain:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<list>
    <share>gov2login</share>
</list>
```

### Table Mapping

> **Sejak v2.0.3, `dbTables.xml` opsional.** App yang tidak menyentuh database (tier statis) tidak perlu membuat file ini. Bila file absen, error `TableConfigFileNotExist` baru muncul saat `$this->tbl->{nama}` benar-benar diakses — app ber-DB yang lupa file config tetap mendapat pesan yang sama.

Define table names di `apps/{app}/xml/dbTables.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<list>
    <table name="users">users</table>
    <table name="items">items_table</table>
    <table name="categories">ref_categories</table>
</list>
```

Access tables via:

```php
$this->tbl->users      // "users"
$this->tbl->items      // "items_table"
$this->tbl->categories // "ref_categories"
```

### Connection

```php
<?php namespace App\myapp\model;

use DB;

class items extends \Gov2lib\crudModel {
    function __construct ($_dsn="") {
        global $config;
        $this->templateDir = __DIR__."/../view";
        $path = explode("\\", __CLASS__);
        $this->className = $path[sizeof($path)-1];
        $this->controller = __DIR__."/../".$this->className.".php";
        $this->tbl = new \stdClass();
        
        // Connect to database
        parent::__construct(trim($config->domain->attr['dsn']));
        
        // Set primary table
        $this->tbl->table = "items";
    }
}
```

## MeekroDB Usage

### Basic Queries

#### SELECT Queries

```php
// Select all
$results = DB::query("SELECT * FROM %b", $this->tbl->table);

// Select with WHERE
$results = DB::query("SELECT * FROM %b WHERE status=%s", 
    $this->tbl->table, 'active');

// Select single row
$user = DB::queryFirstRow("SELECT * FROM %b WHERE id=%i", 
    $this->tbl->users, $id);

// Select single field
$name = DB::queryFirstField("SELECT nama FROM %b WHERE id=%i", 
    $this->tbl->users, $id);

// Select column
$ids = DB::queryFirstColumn("SELECT id FROM %b WHERE status=%s", 
    $this->tbl->items, 'active');

// Count
$count = DB::queryFirstField("SELECT COUNT(*) FROM %b", $this->tbl->table);
```

#### Placeholders

| Placeholder | Type | Example |
|------------|------|---------|
| `%s` | String | `WHERE name=%s`, 'John' |
| `%i` | Integer | `WHERE id=%i`, 123 |
| `%d` | Double | `WHERE price=%d`, 99.99 |
| `%b` | Table/field name | `SELECT * FROM %b`, 'users' |
| `%l` | Literal | `WHERE %l`, '1=1' |
| `%%` | Escape % | `LIKE '%%search%%'` |

### INSERT Operations

```php
// Simple insert
DB::insert($this->tbl->table, [
    'nama' => 'John Doe',
    'email' => 'john@example.com',
    'status' => 'active',
    'created_at' => DB::sqleval('NOW()')
]);

// Get last insert ID
$id = DB::insertId();

// Insert or update (ON DUPLICATE KEY)
DB::insertUpdate($this->tbl->table, [
    'id' => $id,
    'nama' => 'John Doe',
    'email' => 'john@example.com'
]);

// Insert ignore
DB::insertIgnore($this->tbl->table, [
    'email' => 'john@example.com',
    'nama' => 'John'
]);

// Batch insert
$data = [
    ['nama' => 'John', 'email' => 'john@example.com'],
    ['nama' => 'Jane', 'email' => 'jane@example.com'],
];
DB::insert($this->tbl->table, $data);
```

### UPDATE Operations

```php
// Simple update
DB::update($this->tbl->table, 
    ['nama' => 'John Updated', 'status' => 'inactive'],
    "id=%i", $id
);

// Update with WHERE clause
DB::update($this->tbl->table,
    ['status' => 'archived'],
    "created_at < %s", '2023-01-01'
);

// Update with limit
DB::update($this->tbl->table,
    ['status' => 'processed'],
    "status=%s LIMIT 100", 'pending'
);
```

### DELETE Operations

```php
// Delete by ID
DB::delete($this->tbl->table, "id=%i", $id);

// Delete with WHERE
DB::delete($this->tbl->table, "status=%s AND created_at < %s", 
    'inactive', '2023-01-01');

// Delete all (be careful!)
DB::delete($this->tbl->table, "1=1");
```

### Complex Queries

#### JOINs

```php
$results = DB::query("
    SELECT t1.*, t2.category_name, t3.user_name
    FROM %b t1
    LEFT JOIN %b t2 ON t1.category_id = t2.id
    LEFT JOIN %b t3 ON t1.user_id = t3.id
    WHERE t1.status=%s
    ORDER BY t1.created_at DESC
", $this->tbl->items, $this->tbl->categories, $this->tbl->users, 'active');
```

#### Subqueries

```php
$results = DB::query("
    SELECT * FROM %b
    WHERE id IN (
        SELECT item_id FROM %b WHERE user_id=%i
    )
", $this->tbl->items, $this->tbl->favorites, $user_id);
```

#### GROUP BY

```php
$stats = DB::query("
    SELECT category_id, COUNT(*) as total, AVG(price) as avg_price
    FROM %b
    WHERE status=%s
    GROUP BY category_id
    HAVING total > %i
", $this->tbl->items, 'active', 10);
```

### WhereClause Builder

Untuk WHERE clause yang kompleks:

```php
$where = new \WhereClause('and');
$where->add("status=%s", 'active');
$where->add("created_at >= %s", '2024-01-01');

if ($category_id) {
    $where->add("category_id=%i", $category_id);
}

if ($search) {
    $where->add("(nama LIKE %s OR description LIKE %s)", 
        "%$search%", "%$search%");
}

$results = DB::query("SELECT * FROM %b WHERE %l", 
    $this->tbl->table, $where);
```

### Transactions

```php
try {
    DB::startTransaction();
    
    // Multiple operations
    DB::insert($this->tbl->orders, [
        'user_id' => $user_id,
        'total' => $total
    ]);
    $order_id = DB::insertId();
    
    foreach ($items as $item) {
        DB::insert($this->tbl->order_items, [
            'order_id' => $order_id,
            'item_id' => $item['id'],
            'quantity' => $item['qty']
        ]);
    }
    
    DB::commit();
} catch (\MeekroDBException $e) {
    DB::rollback();
    throw $e;
}
```

### Utility Methods

```php
// Get column list
$columns = DB::columnList($this->tbl->table);

// Get table list
$tables = DB::tableList();

// Check if table exists
$exists = DB::tableExists('my_table');
```

## CRUD Operations

Framework menyediakan built-in CRUD methods via `Gov2lib\crudModel`.

### doAdd() - Insert Record

```php
function add ($data) {
    global $self, $doc;
    
    // Remove cmd from data
    unset($data['cmd']);
    
    // Insert
    $_id = $self->doAdd($data);
    
    // Return response
    return $doc->response("is-success", "refreshTable", $_id);
}
```

**What doAdd() does:**
1. Validates data
2. Inserts into `$this->tbl->table`
3. Handles `parent_id` and `level` for hierarchical data
4. Updates parent's `children` count
5. Returns insert ID

### doRead() - Read Single Record

```php
function read ($vars) {
    global $self, $doc;
    
    $data = $self->doRead($vars['id']);
    
    return $doc->responseGet($data);
}
```

**Returns:** Array with record data or empty array if not found.

### doUpdate() - Update Record

```php
function update ($data) {
    global $self, $doc;
    
    $self->doUpdate($data);
    
    return $doc->response("is-success", "refreshTable");
}
```

**What doUpdate() does:**
1. Validates data (requires `id` field)
2. Updates record
3. Handles `parent_id` changes (updates children counts)
4. Updates `level` if parent changed

### doDel() - Delete Record

```php
function del ($data) {
    global $self, $doc;
    
    $self->doDel($data['id']);
    
    return $doc->response("is-success", "refreshTable");
}
```

**What doDel() does:**
1. Deletes record
2. Updates parent's `children` count

### doBrowse() - Paginated List

```php
function browse ($vars) {
    global $self, $doc;
    
    $data = $self->doBrowse($vars['scroll'], $parent_id);
    
    return $doc->responseGet($data);
}
```

**Parameters:**
- `$scroll`: Page number
- `$parent_id`: Optional parent filter

**Returns:** Array of records with pagination.

### doCountChildren() - Count Records

```php
function count ($vars) {
    global $self, $doc;
    
    $data = $self->doCountChildren($parent_id);
    
    return $doc->responseGet($data);
}
```

## Custom Queries

### Pagination

```php
function getRecords($scroll, $filter = "") {
    // Calculate LIMIT clause
    $scrolled = $this->scroll($scroll);
    // Returns: "offset,count" e.g. "0,50" or "50,50"
    
    try {
        $_query = "SELECT * FROM {$this->tbl->table} 
                   WHERE status=%s 
                   ORDER BY id DESC 
                   LIMIT $scrolled";
        
        return DB::query($_query, $filter);
    } catch (\MeekroDBException $e) {
        $this->exceptionHandler($e->getMessage());
    }
}
```

Set items per page:

```php
// In model constructor
$this->scrollInterval = 50; // Default is 1000
```

### Search

```php
function searchRecords($search, $scroll) {
    $scrolled = $this->scroll($scroll);
    
    try {
        $_query = "SELECT * FROM {$this->tbl->table}
                   WHERE (nama LIKE %ss OR description LIKE %ss)
                   ORDER BY nama ASC
                   LIMIT $scrolled";
        
        $search_term = "%$search%";
        return DB::query($_query, $search_term, $search_term);
    } catch (\MeekroDBException $e) {
        $this->exceptionHandler($e->getMessage());
    }
}
```

### Filtering

```php
function getFilteredRecords($filters, $scroll) {
    $scrolled = $this->scroll($scroll);
    $where = new \WhereClause('and');
    
    if (!empty($filters['status'])) {
        $where->add("status=%s", $filters['status']);
    }
    
    if (!empty($filters['category_id'])) {
        $where->add("category_id=%i", $filters['category_id']);
    }
    
    if (!empty($filters['date_from'])) {
        $where->add("created_at >= %s", $filters['date_from']);
    }
    
    if (!empty($filters['date_to'])) {
        $where->add("created_at <= %s", $filters['date_to']);
    }
    
    try {
        return DB::query("SELECT * FROM %b WHERE %l ORDER BY id DESC LIMIT $scrolled",
            $this->tbl->table, $where);
    } catch (\MeekroDBException $e) {
        $this->exceptionHandler($e->getMessage());
    }
}
```

## Hierarchical Data

Framework mendukung parent-child relationships dengan fields:

- `id` - Primary key
- `parent_id` - Parent record ID (0 for root)
- `level` - Hierarchy level (1, 2, 3, ...)
- `children` - Count of direct children

### Example Schema

```sql
CREATE TABLE wilayah (
    id INT AUTO_INCREMENT PRIMARY KEY,
    parent_id INT DEFAULT 0,
    level INT DEFAULT 1,
    nama VARCHAR(255) NOT NULL,
    kode VARCHAR(50),
    children INT DEFAULT 0,
    INDEX idx_parent (parent_id),
    INDEX idx_level (level)
) ENGINE=InnoDB;
```

### Insert Hierarchical Data

```php
// Root level (Provinsi)
$prov_data = [
    'nama' => 'Jawa Barat',
    'kode' => '32',
    'parent_id' => 0,
    'level' => 1
];
$prov_id = $self->doAdd($prov_data);

// Level 2 (Kota/Kabupaten)
$kota_data = [
    'nama' => 'Kota Bandung',
    'kode' => '3273',
    'parent_id' => $prov_id,
    'level' => 2
];
$kota_id = $self->doAdd($kota_data);

// Level 3 (Kecamatan)
$kec_data = [
    'nama' => 'Coblong',
    'kode' => '327305',
    'parent_id' => $kota_id,
    'level' => 3
];
$kec_id = $self->doAdd($kec_data);
```

**doAdd() automatically:**
- Sets correct `level`
- Updates parent's `children` count

### Browse by Parent

```php
// Get all children of a parent
$children = $self->doBrowse($page, $parent_id);

// Get root level items
$provinces = $self->doBrowse($page, 0);
```

### Breadcrumb

```php
$breadcrumb = $self->setBreadcrumb($kec_id, 'nama', 'kode');
// Returns:
// [
//   ['id' => $prov_id, 'nama' => 'Jawa Barat', 'kode' => '32'],
//   ['id' => $kota_id, 'nama' => 'Kota Bandung', 'kode' => '3273'],
//   ['id' => $kec_id, 'nama' => 'Coblong', 'kode' => '327305']
// ]
```

## Validation

### Basic Validation

```php
function validateData($data) {
    $errors = [];
    
    // Required fields
    if (empty($data['nama'])) {
        $errors['nama'] = 'Nama harus diisi';
    }
    
    // Email validation
    if (!empty($data['email']) && !filter_var($data['email'], FILTER_VALIDATE_EMAIL)) {
        $errors['email'] = 'Email tidak valid';
    }
    
    // Length validation
    if (strlen($data['nama']) < 3) {
        $errors['nama'] = 'Nama minimal 3 karakter';
    }
    
    // Numeric validation
    if (!empty($data['age']) && !is_numeric($data['age'])) {
        $errors['age'] = 'Umur harus berupa angka';
    }
    
    // Range validation
    if (!empty($data['age']) && ($data['age'] < 0 || $data['age'] > 150)) {
        $errors['age'] = 'Umur tidak valid';
    }
    
    return $errors;
}
```

### Unique Validation

```php
function validateUnique($field, $value, $id = null) {
    $where = "$field=%s";
    $params = [$value];
    
    // Exclude current record when updating
    if ($id) {
        $where .= " AND id<>%i";
        $params[] = $id;
    }
    
    $exists = DB::queryFirstField("SELECT COUNT(*) FROM %b WHERE $where",
        $this->tbl->table, ...$params);
    
    return $exists == 0;
}

// Usage
if (!$self->validateUnique('email', $data['email'], $data['id'] ?? null)) {
    $errors['email'] = 'Email sudah digunakan';
}
```

### Foreign Key Validation

```php
function validateForeignKey($table, $id) {
    $exists = DB::queryFirstField("SELECT COUNT(*) FROM %b WHERE id=%i",
        $table, $id);
    return $exists > 0;
}

// Usage
if (!$self->validateForeignKey($this->tbl->categories, $data['category_id'])) {
    $errors['category_id'] = 'Kategori tidak valid';
}
```

## Error Handling

### Try-Catch Pattern

```php
try {
    $result = DB::query("SELECT * FROM %b WHERE id=%i", 
        $this->tbl->table, $id);
} catch (\MeekroDBException $e) {
    $this->exceptionHandler($e->getMessage());
}
```

### Custom Exception Handling

```php
try {
    $result = DB::query($query);
} catch (\MeekroDBException $e) {
    // Log error
    error_log("DB Error: " . $e->getMessage());
    
    // User-friendly error
    throw new \Exception("DBError:Terjadi kesalahan pada database");
}
```

## Database Schema Examples

### Users Table

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    account_id INT UNIQUE,
    fullname VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    status ENUM('pending', 'active', 'suspended') DEFAULT 'pending',
    role ENUM('guest', 'member', 'admin', 'webmaster') DEFAULT 'guest',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_email (email),
    INDEX idx_status (status),
    INDEX idx_role (role)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### Items Table (with hierarchy)

```sql
CREATE TABLE items (
    id INT AUTO_INCREMENT PRIMARY KEY,
    parent_id INT DEFAULT 0,
    level INT DEFAULT 1,
    nama VARCHAR(255) NOT NULL,
    description TEXT,
    category_id INT,
    price DECIMAL(15,2) DEFAULT 0,
    stock INT DEFAULT 0,
    status ENUM('draft', 'active', 'archived') DEFAULT 'draft',
    children INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_parent (parent_id),
    INDEX idx_level (level),
    INDEX idx_category (category_id),
    INDEX idx_status (status),
    FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### Pivot/Junction Table

```sql
CREATE TABLE user_roles (
    user_id INT NOT NULL,
    role_id INT NOT NULL,
    assigned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id, role_id),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (role_id) REFERENCES roles(id) ON DELETE CASCADE
) ENGINE=InnoDB;
```

## Best Practices

### 1. Use Placeholders

```php
// BAD - SQL Injection risk
$results = DB::query("SELECT * FROM users WHERE email='$email'");

// GOOD - Safe with placeholders
$results = DB::query("SELECT * FROM %b WHERE email=%s", 
    $this->tbl->users, $email);
```

### 2. Use Transactions

```php
// For multiple related operations
DB::startTransaction();
try {
    DB::insert($table1, $data1);
    DB::insert($table2, $data2);
    DB::commit();
} catch (\Exception $e) {
    DB::rollback();
    throw $e;
}
```

### 3. Index Your Tables

```sql
-- Add indexes for frequently queried columns
CREATE INDEX idx_status ON items(status);
CREATE INDEX idx_created_at ON items(created_at);
CREATE INDEX idx_user_email ON users(email);
```

### 4. Limit Result Sets

```php
// Always use LIMIT for lists
$results = DB::query("SELECT * FROM %b LIMIT 100", $table);

// Use pagination
$scrolled = $this->scroll($page);
$results = DB::query("SELECT * FROM %b LIMIT $scrolled", $table);
```

### 5. Validate Before Save

```php
// Always validate user input
$errors = $self->validateData($data);
if (!empty($errors)) {
    throw new \Exception("ValidationError:" . json_encode($errors));
}

$self->doAdd($data);
```

### 6. Use try-catch

```php
// Always wrap DB operations
try {
    $result = DB::query($query);
} catch (\MeekroDBException $e) {
    $this->exceptionHandler($e->getMessage());
}
```

## Next Steps

- 🔐 [Authentication Guide](07-Authentication) - User auth & RBAC
- 🧩 [Components](08-Components) - Reusable UI components
- 📡 [API Development](18-API-Reference) - Building APIs
- 🎯 [Advanced Patterns](03-Architecture) - Complex queries

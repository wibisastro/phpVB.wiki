# Authentication Guide

Panduan lengkap sistem autentikasi dan otorisasi di phpVB Framework.

## Authentication System

phpVB menggunakan JWT-based session dengan `SessionInterface` contract (v5.0.2+) dan support untuk:
- ✅ Local authentication
- ✅ SSO (Single Sign-On)
- ✅ OAuth2/Keycloak
- ✅ RBAC (Role-Based Access Control)
- ✅ Privilege management

## Session Management

### JWT Token Storage

Session disimpan sebagai JWT token di cookie `Gov2Session`.

**Cookie Configuration:**
- **Name:** `Gov2Session`
- **Algorithm:** HS256
- **Timeout:** 24 hours
- **Library:** firebase/php-jwt ^6.11

### Session Data Structure

```php
$this->ses->val = [
    'account_id' => 123,        // SSO account ID
    'fullname' => 'John Doe',   // User full name
    'email' => 'john@example.com', // User email
    'userRole' => 'member',     // Current role
    'id' => 456,                // Local member ID
    'status' => 'active',       // Account status
    'pageID' => 'myapp',        // Current app
    'privilege' => [],          // Privilege data
    'portal' => 'master',       // Portal DSN name
];
```

### Session Methods

#### sesSave() - Create Session

```php
// Create session with data
$self->ses->sesSave([
    'account_id' => $account_id,
    'fullname' => $fullname,
    'email' => $email,
    'userRole' => 'member'
], $redirect = true);

// JWT encoded and stored in cookie
// If redirect=true, redirects to home page
```

#### sesRead() - Read Session

```php
// Automatically called by framework
$self->ses->sesRead($_COOKIE['Gov2Session']);

// Access session data
$account_id = $self->ses->val['account_id'];
$fullname = $self->ses->val['fullname'];
$role = $self->ses->val['userRole'];
```

#### sesReset() - Clear Session

```php
// Logout user
$self->ses->sesReset();

// Cookie deleted, session cleared
```

## Authentication

### Role Hierarchy

```
public (0)
  └── guest (1)
        └── pimpinan (2)
              └── member (3)
                    └── admin (4)
                          └── webmaster (5)
                                └── owner (6)
```

#### UserRole Enum (v5.0.1+)

Sejak v5.0.1, role hierarchy didefinisikan sebagai PHP Enum:

```php
use Gov2lib\Enums\UserRole;

$role = UserRole::MEMBER;
$role->level();          // 3
$role->hasPrivilege(UserRole::GUEST);  // true (member > guest)

// Convert dari legacy string
$role = UserRole::fromLegacy('admin');  // UserRole::ADMIN

// Get semua roles sebagai array (untuk dropdown, dll)
$roles = UserRole::toLegacyArray();
// ['public' => 0, 'guest' => 1, 'pimpinan' => 2, ...]
```

Role juga masih didefinisikan sebagai MySQL ENUM di member table:
```sql
role ENUM('guest', 'pimpinan', 'member', 'admin', 'webmaster')
```

### authenticate() Method

```php
function myController () {
    global $self;
    
    // Require specific role or higher
    $self->ses->authenticate('member');
    
    // Continue with authenticated user
}
```

**Available Levels:**
```php
'public'    // Anyone (no login required)
'guest'     // Logged in users
'pimpinan'  // Pimpinan role
'member'    // Member role or higher
'admin'     // Admin role or higher
'webmaster' // Webmaster only
'owner'     // Owner only (v5.0.1+)
```

### Authentication Flow

```
authenticate($privilege)
  |
  ├─> Check shift time (AM/PM/ALL)
  ├─> Check session exists
  ├─> Read member record (auto-create if needed)
  ├─> Check account status (pending/suspended)
  ├─> Check superuser XML
  ├─> Compare role levels
  |
  └─> Success: continue
      Fail: throw Exception
```

### Page Access Control

#### In Controller

```php
class myController {
    function index () {
        global $self, $doc;
        
        // Require member level
        $self->ses->authenticate('member');
        
        // User authenticated, continue
        $doc->body("user", $self->ses->val);
        $self->content();
    }
    
    function adminOnly () {
        global $self;
        
        // Require admin level
        $self->ses->authenticate('admin');
        
        // Only admins can access
    }
}
```

### Error Handling

#### Modern (v5.0.1+ Typed Exceptions)

```php
use Gov2lib\Exceptions\AuthenticationException;
use Gov2lib\Exceptions\AuthorizationException;

try {
    $self->ses->authenticate('admin');
} catch (AuthenticationException $e) {
    // 401 - User not logged in
    // Redirect to login
    header("Location: /gov2login");
    exit;
} catch (AuthorizationException $e) {
    // 403 - Insufficient role
    return $doc->response("is-danger", "showError");
}
```

#### Legacy (string-based)

```php
try {
    $self->ses->authenticate('admin');
} catch (\Exception $e) {
    // Handle authentication errors:
    // - NotLogin: User not logged in
    // - Unauthorized: Insufficient role
    // - Pending: Account pending activation
    // - Suspended: Account suspended
    // - WrongTime: Outside shift hours

    if (strpos($e->getMessage(), 'NotLogin') !== false) {
        // Redirect to login
        header("Location: /gov2login");
        exit;
    }
}
```

## Authorization

### authorize() Method

Checks privilege for specific resources:

```php
$self->ses->authorize(
    $resource_id,     // Resource ID (e.g., wilayah_id)
    'wilayah',        // Resource table
    'member',         // Required role
    3                 // Required level
);
```

### Authorization Flow

```
authorize($id, $structure, $role, $level)
  |
  ├─> Read resource from table
  ├─> Get level role mapping
  ├─> Check privilege table (member_id + level_id)
  |
  └─> Found: authorisation = 'authorized'
      Not found: throw Unauthorized
```

### Example Usage

```php
function editWilayah ($vars) {
    global $self, $doc;
    
    $wilayah_id = $vars['id'];
    
    // Check if user has privilege to edit this wilayah
    $self->ses->authorize($wilayah_id, 'wilayah', 'member', 3);
    
    // User authorized, continue
    $data = $self->doRead($wilayah_id);
    return $doc->responseGet($data);
}
```

### Privilege Table Schema

```sql
CREATE TABLE privilege (
    id INT AUTO_INCREMENT PRIMARY KEY,
    member_id INT NOT NULL,
    level_id INT NOT NULL,
    level INT DEFAULT 1,
    level_label VARCHAR(50),
    authorisation ENUM('authorized', 'denied') DEFAULT 'authorized',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_member (member_id),
    INDEX idx_level (level_id),
    FOREIGN KEY (member_id) REFERENCES member(id) ON DELETE CASCADE
) ENGINE=InnoDB;
```

## Superuser System

### Configuration

Define superusers in `apps/{app}/xml/superuser.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<list>
    <role name="webmaster">
        <account_id>1</account_id>
        <account_id>2</account_id>
        <account_id>3</account_id>
    </role>
    
    <role name="admin" id="123">
        <account_id>4</account_id>
        <account_id>5</account_id>
    </role>
</list>
```

**Attributes:**
- `name`: Role to assign
- `id`: Optional scope to organization ID

### How It Works

```php
// Called during authenticate()
$isSuperuser = $self->ses->checkSuperuser();

if ($isSuperuser) {
    // User is superuser, bypass normal role checks
    return true;
}
```

Superusers:
- Bypass role hierarchy checks
- Can access any resource
- Useful for system administrators

## SSO Integration

### Configuration

```xml
<!-- core/config/config.{stage}.xml -->
<platform>
    <ssonode>http://sso.example.com</ssonode>
    <apikey>http://sso.example.com/gov2api</apikey>
    <logoutpath>/slogout.php</logoutpath>
</platform>
```

### Login Flow

```
1. User visits protected page
   └─> NotLogin exception
       └─> Redirect to SSO login
   
2. SSO Node (/slogin.php?cmd=request&client=domain.com)
   └─> User enters credentials
       └─> SSO validates
           └─> Returns token
   
3. Callback (/gov2login/auth/sessave/{token})
   └─> sesSave() creates JWT session
       └─> Redirect to app
```

### Login Controller

```php
function login () {
    global $config;
    
    // Redirect to SSO login
    $ssonode = $config->platform->ssonode;
    $client = $_SERVER["SERVER_NAME"];
    
    header("Location: $ssonode/slogin.php?cmd=request&client=$client");
    exit;
}

function sessave ($vars) {
    global $self;
    
    $token = $vars['token'];
    
    // Decode token data
    $data = $self->envRead($token);
    
    // Create session
    $self->ses->sesSave($data, $redirect = true);
}
```

### Logout Flow

```php
function logout () {
    global $self, $config;
    
    // Clear local session
    $self->ses->sesReset();
    
    // Redirect to SSO logout
    $ssonode = $config->platform->ssonode;
    $client = $_SERVER["SERVER_NAME"];
    
    header("Location: $ssonode/slogout.php?client=$client");
    exit;
}
```

## OAuth2 / Keycloak

### Configuration

```xml
<!-- core/config/config.{stage}.xml -->
<keycloak>
    <active>1</active>
    <urlAuthorize>https://sso.example.com/realms/{realm}/protocol/openid-connect/auth</urlAuthorize>
    <urlAccessToken>https://sso.example.com/realms/{realm}/protocol/openid-connect/token</urlAccessToken>
    <urlResourceOwnerDetails>https://sso.example.com/realms/{realm}/protocol/openid-connect/userinfo</urlResourceOwnerDetails>
    <urlPurgeToken>https://sso.example.com/realms/{realm}/protocol/openid-connect/logout</urlPurgeToken>
</keycloak>

<domain>
    <myapp.example.com 
        dsn="master" 
        clientId="myapp-client" 
        clientSecret="secret123" 
        realm="myrealm">
        myapp
    </myapp.example.com>
</domain>
```

### OAuth2 Login Flow

```
1. NotLogin detected + Keycloak active
   └─> GenericProvider::getAuthorizationUrl()
       └─> Store oauth2state in $_SESSION
           └─> Redirect to Keycloak
   
2. User authenticates at Keycloak
   └─> Keycloak redirects back with code
   
3. Callback (/gov2login/auth/cloakcode/{state}/{session_state}/{code})
   └─> Validate state
       └─> Exchange code for access token
           └─> Get user info
               └─> Create session
                   └─> Redirect to app
```

### OAuth2 Implementation

```php
use GuzzleHttp\Client;
use League\OAuth2\Client\Provider\GenericProvider;

function cloakcode ($vars) {
    global $self, $config;
    
    // Validate state
    if ($vars['state'] !== $_SESSION['oauth2state']) {
        throw new \Exception("InvalidState:OAuth2 state mismatch");
    }
    
    // Setup provider
    $provider = new GenericProvider([
        'clientId' => $config->domain->attr['clientId'],
        'clientSecret' => $config->domain->attr['clientSecret'],
        'redirectUri' => "https://{$_SERVER['SERVER_NAME']}/gov2login/auth/cloakcode",
        'urlAuthorize' => $config->keycloak->urlAuthorize,
        'urlAccessToken' => $config->keycloak->urlAccessToken,
        'urlResourceOwnerDetails' => $config->keycloak->urlResourceOwnerDetails
    ]);
    
    // Exchange code for token
    $accessToken = $provider->getAccessToken('authorization_code', [
        'code' => $vars['code']
    ]);
    
    // Get user info
    $resourceOwner = $provider->getResourceOwner($accessToken);
    $user = $resourceOwner->toArray();
    
    // Create session
    $self->ses->sesSave([
        'account_id' => $user['sub'],
        'fullname' => $user['name'],
        'email' => $user['email'],
        'userRole' => 'member'
    ], true);
}
```

### Keycloak Logout

```php
function logout () {
    global $self, $config;
    
    // Get refresh token from session
    $refresh_token = $self->ses->val['refresh_token'] ?? '';
    
    // Purge token at Keycloak
    if ($refresh_token) {
        $client = new Client();
        $client->post($config->keycloak->urlPurgeToken, [
            'form_params' => [
                'client_id' => $config->domain->attr['clientId'],
                'client_secret' => $config->domain->attr['clientSecret'],
                'refresh_token' => $refresh_token
            ]
        ]);
    }
    
    // Clear local session
    $self->ses->sesReset();
    
    // Redirect
    header("Location: /");
    exit;
}
```

## Member Management

### Auto-Create Member

Framework automatically creates local member record on first login:

```php
// Called during authenticate()
$member = $self->ses->memberRead($account_id);

if (!$member) {
    // Create member record
    $self->ses->insertMember([
        'account_id' => $account_id,
        'fullname' => $fullname,
        'email' => $email,
        'status' => 'active',
        'role' => 'guest'
    ]);
}
```

### Member Table Schema

```sql
CREATE TABLE member (
    id INT AUTO_INCREMENT PRIMARY KEY,
    account_id INT UNIQUE NOT NULL,
    fullname VARCHAR(255) NOT NULL,
    email VARCHAR(255),
    status ENUM('pending', 'active', 'suspended') DEFAULT 'pending',
    role ENUM('guest', 'pimpinan', 'member', 'admin', 'webmaster') DEFAULT 'guest',
    level INT DEFAULT 1,
    level_id INT DEFAULT 0,
    level_label VARCHAR(50),
    login_count INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_account (account_id),
    INDEX idx_email (email),
    INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### Member CRUD

```php
// Read member
$member = DB::queryFirstRow("SELECT * FROM %b WHERE id=%i", 
    $this->tbl->member, $member_id);

// Update member
DB::update($this->tbl->member, [
    'fullname' => $fullname,
    'email' => $email,
    'status' => 'active'
], "id=%i", $member_id);

// Change role
DB::update($this->tbl->member, [
    'role' => 'admin'
], "id=%i", $member_id);
```

## API Authentication

### Bearer Token

API menggunakan JWT token di Authorization header:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### authorize() for API

```php
class api {
    function __construct () {
        global $self;
        
        // Validate API token
        $self->authorize();
        
        // Token stored in $self->token
    }
    
    function getData ($vars) {
        global $self, $doc;
        
        // Check dataset permission
        if (!in_array('mydata', $self->token->dataset)) {
            return $doc->responseAuth(['error' => 'Unauthorized']);
        }
        
        // Return data
        $data = $self->fetchData($vars['id']);
        return $doc->responseGet($data);
    }
}
```

### API Token Structure

```json
{
    "account_id": 123,
    "fullname": "API User",
    "email": "api@example.com",
    "dataset": ["mydata", "reports"],
    "aud": "api.example.com",
    "exp": 1735689600
}
```

## Shift/Time Control

### Configuration

```xml
<!-- core/config/shift.xml -->
<shifts>
    <shift name="AM" start="08:00" end="12:00" />
    <shift name="PM" start="13:00" end="17:00" />
    <shift name="ALL" start="00:00" end="23:59" />
</shifts>
```

### Domain Configuration

```xml
<domain>
    <app.example.com dsn="master" shift="AM">
        myapp
    </app.example.com>
</domain>
```

### Time Check

```php
// Called during authenticate()
$shift = $config->domain->attr['shift'];

if ($shift !== 'ALL') {
    // Check current time against shift hours
    if (!$self->ses->checkShiftTime($shift)) {
        throw new \Exception("WrongTime:Access only allowed during $shift hours");
    }
}
```

## Best Practices

### 1. Always Authenticate

```php
function index () {
    global $self;
    
    // ALWAYS authenticate first
    $self->ses->authenticate('member');
    
    // Then proceed
}
```

### 2. Use Appropriate Role Level

```php
// Public page - anyone
$self->ses->authenticate('public');

// User dashboard - logged in users
$self->ses->authenticate('guest');

// Data management - members
$self->ses->authenticate('member');

// Admin panel - admins only
$self->ses->authenticate('admin');
```

### 3. Check Authorization for Resources

```php
function editItem ($vars) {
    global $self;
    
    // Authenticate user
    $self->ses->authenticate('member');
    
    // Authorize access to specific item
    $self->ses->authorize($vars['id'], 'items', 'member', 2);
    
    // Proceed with edit
}
```

### 4. Handle Auth Errors Gracefully

```php
try {
    $self->ses->authenticate('admin');
} catch (\Exception $e) {
    // Log error
    error_log("Auth error: " . $e->getMessage());
    
    // Show user-friendly message
    $doc->error['auth'] = 'Access denied';
    return $doc->response("is-danger", "showError");
}
```

### 5. Secure API Endpoints

```php
class api {
    function __construct () {
        global $self;
        
        // Validate token for ALL API methods
        $self->authorize();
    }
}
```

## gov2login App — Catatan Behavior Nyata

Bagian ini mendokumentasikan behavior aktual sistem login yang ditemukan saat debugging,
bukan teori — melainkan hasil observasi langsung dari kode yang berjalan.

### Pola authenticate() di gov2login/index.php

```php
function index () {
    global $self, $doc;
    $self->ses->authenticate('public');  // siapa pun boleh akses
    if ($self->ses->val['account_id']) {
        $self->content("profile.html"); // sudah login → tampilkan profil
    } else {
        $self->content("notLogin.html"); // belum login → tampilkan form login
    }
}

function profile () {
    global $self, $doc;
    $self->ses->authenticate('guest'); // harus login, kalau tidak → NotLogin error
    $self->content("profile.html");
}
```

Kunci: `authenticate('public')` **tidak** memanggil `memberRead()`, jadi tidak ada akses
database sama sekali. Pengecekan login dilakukan manual via `$self->ses->val['account_id']`.

### STAGE dan Bypass Auth

`authenticate()` dan `authorize()` punya mode bypass berdasarkan STAGE:

| STAGE     | Behavior                                                        |
|-----------|-----------------------------------------------------------------|
| `local`   | Bypass semua auth — set fake session, tidak hit database        |
| `dev`     | Auth penuh — baca JWT session, hit database, cek tabel member   |
| `prod`    | Auth penuh — sama seperti dev                                   |

```php
// core/lib/gov2session.php
} elseif (STAGE != 'local') {
    // auth penuh: cek session, memberRead(), cek role, dll
} else {
    // STAGE == 'local': bypass, set fake data
    $doc->body("_SESSION['fullname']", 'Development');
    $doc->body("_SESSION['account_id']']", '-1');
}
```

> **Catatan:** Sebelumnya kondisi bypass adalah `STAGE == 'dev'`, sehingga server deploy
> yang STAGE-nya `dev` tidak pernah menjalankan auth penuh dan tidak pernah hit database.
> Diubah ke `local` agar `dev` tetap menjalankan auth nyata.

STAGE ditentukan di `core/config/index.php` berdasarkan `SERVER_NAME` yang cocok di file
`config.{stage}.xml`:

```php
$stages = array('dev'); // daftar stage yang dicek
foreach ($stages as $stage) {
    if ($config->domain->{$_SERVER["SERVER_NAME"]}) {
        define('STAGE', $stage);
        break;
    }
}
```

### Flow authenticate() saat user sudah login

Ketika `authenticate('guest')` dipanggil dan user sudah punya session JWT:

```
1. val['account_id'] ada → tidak throw NotLogin
2. val['id'] belum ada (session baru dari SSO) → panggil memberRead()
3. memberRead() → SELECT * FROM member WHERE account_id=?
   - Ditemukan → isi val['id'], val['userRole'], val['status'] → sesSave()
   - Tidak ditemukan → insertMember() → INSERT baris baru dengan role='guest'
4. match(status):
   - 'active' → handleAuthorization() → cek role vs pageroles.xml
   - 'pending' → throw Pending
   - 'suspended' → throw Suspended
5. handleAuthorization() → getRoleLevel('member','role') → compare userRole vs privilege
```

### pageroles.xml — Level Numerik

Level role diambil dari urutan ENUM di kolom `role` tabel `member`:

| Role       | Level |
|------------|-------|
| guest      | 1     |
| pimpinan   | 2     |
| member     | 3     |
| admin      | 4     |
| webmaster  | 5     |

File `apps/{pageID}/xml/pageroles.xml` menentukan level minimum per privilege:

```xml
<pageroles>
    <public>0</public>
    <guest>1</guest>
    <member>3</member>
    <admin>4</admin>
    <webmaster>5</webmaster>
</pageroles>
```

**Gotcha:** `authenticate('member')` butuh level 3 — user dengan role `guest` (level 1)
akan kena `Unauthorized`. Untuk halaman yang cukup login saja, gunakan `authenticate('guest')`.

### superuser.xml — Opsional

`checkSuperuser()` memanggil `readXML($pageID, "superuser")`. File ini **opsional** —
jika tidak ada, `checkSuperuser()` langsung return `false` (tidak ada superuser) dan
eksekusi lanjut normal.

```php
// core/lib/gov2session.php — checkSuperuser()
$_superuser = $this->readXML($getPageID, "superuser");
if (!$_superuser) {
    return false; // tidak ada superuser, lanjut normal
}
```

> **Catatan historis:** Sebelum fix ini, jika file tidak ada, `readXML()` return `null`
> dan `foreach(null->role ...)` menyebabkan **fatal Error di PHP 8.4** yang tidak
> tertangkap oleh `catch (\Exception $e)`. Sudah diperbaiki.

Jika ingin mendefinisikan superuser, buat file di:

```
apps/{pageID}/xml/superuser.xml
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<superuser>
    <role name="webmaster">
        <account_id>4</account_id>
    </role>
</superuser>
```

### memberRead() — Error Database Tampil ke Browser

Sebelum fix (lama): `MeekroDBException` di `memberRead()` ditangkap dan disimpan ke
`$doc->error` secara silent — eksekusi lanjut, tidak ada error di browser.

Setelah fix (sekarang): exception di-rethrow sebagai `\Exception` sehingga naik ke
`authenticate()`'s catch block → `$doc->exceptionHandler()` → `render()` menampilkan
halaman error.

```php
// core/lib/gov2session.php — memberRead()
} catch (\MeekroDBException $e) {
    throw new \Exception('DatabaseError:' . $e->getMessage()); // re-throw
}
```

Jika tabel `member` belum dibuat, browser akan menampilkan:
`DatabaseError: Table 'db.member' doesn't exist`

### Profile Page — Render dari Session, Bukan Iframe SSO

Gov2 lama dan phpVB versi awal menggunakan iframe ke `{SSONODE}/sprofile.php` untuk
menampilkan profil. Ini **gagal di browser modern** karena PHP session dari domain SSO
diblokir sebagai third-party cookie.

Solusi: render data langsung dari JWT session (`_SESSION` di Twig):

```html
<!-- apps/gov2login/view/profile.html -->
<h5>{{ _SESSION['fullname'] }}</h5>
<p>{{ _SESSION['email'] }}</p>
<small>Role: {{ _SESSION['userRole'] }}</small>
```

Data yang tersedia di `_SESSION` setelah login SSO:

| Field          | Sumber                    | Keterangan                        |
|----------------|---------------------------|-----------------------------------|
| `account_id`   | SSO JSON response         | ID unik di SSO server             |
| `fullname`     | SSO JSON response         | Nama lengkap                      |
| `email`        | SSO JSON response         | Email                             |
| `photourl`     | SSO JSON response         | URL foto (bisa kosong)            |
| `facebook`     | SSO JSON response         | Facebook (bisa kosong)            |
| `ssokey`       | SSO JSON response         | Session key SSO                   |
| `userRole`     | gov2session (authenticate)| Role dari tabel member            |
| `id`           | gov2session (authenticate)| ID lokal di tabel member          |
| `status`       | gov2session (authenticate)| Status akun (active/pending/...)  |
| `expired_in`   | Keycloak only             | Waktu expired token               |
| `email_verified` | Keycloak only           | Status verifikasi email           |

### Link Ganti Password

Arahkan ke SSO server, bukan iframe (menghindari masalah third-party cookie):

```html
<a href="{{ SSONODE }}/spassword.php?client={{ _SERVER['SERVER_NAME'] }}" target="_blank">
    Ganti Password
</a>
```

## Next Steps

- 🧩 [Components](08-Components) - UI components
- 📡 [API Development](09-API-Development) - Building APIs
- 🎯 [Advanced Patterns](10-Advanced-Patterns) - Complex auth patterns
- 🔧 [Troubleshooting](11-Troubleshooting) - Common issues

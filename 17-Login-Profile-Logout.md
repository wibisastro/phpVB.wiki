# Login, Profile & Logout

Panduan routing login, profile, dan logout di phpVB Framework. Ketiga fitur ini ditumpangkan (piggy-back) pada controller app yang sedang aktif — URL `gov2login` tidak pernah muncul di browser.

## Konsep: Security by Obscurity

`gov2login` dan `gov2option` adalah **hidden controllers** — tidak tampil di menu dan tidak boleh muncul di URL browser. Akses ke fitur mereka dilakukan melalui route yang ditumpangkan pada app lain:

| Fitur | URL Pattern | Controller Sebenarnya |
|-------|-------------|----------------------|
| Login | `/{app}/login` | `Gov2lib\login` (dari `gov2login`) |
| Profile | `/{app}/profile` | `Gov2lib\login` (dari `gov2login`) |
| Logout | `/{app}/logout` | `Gov2lib\login` (dari `gov2login`) |
| Signup | `/{app}/signup` | `Gov2lib\login` (dari `gov2login`) |
| Reset Password | `/{app}/resetpass` | `Gov2lib\login` (dari `gov2login`) |
| Aktivasi Akun | `/{app}/activate` | `Gov2lib\login` (dari `gov2login`) |
| Options Setup | `/{app}/options/setup` | `Gov2lib\options` (dari `gov2option`) |
| Options View | `/{app}/options/view` | `Gov2lib\options` (dari `gov2option`) |
| Services Setup | `/{app}/services/setup` | `Gov2lib\options` (dari `gov2option`) |
| Services View | `/{app}/services/view_services` | `Gov2lib\options` (dari `gov2option`) |

Contoh: user sedang di app `home`, maka:
- Login: `/home/login`
- Profile: `/home/profile`
- Logout: `/home/logout`
- Reset Password: `/home/resetpass`
- Aktivasi Akun: `/home/activate`

## Alur Redirect

### `/{app}/login`
```
User akses /{app}/login
    ├── Sudah login (account_id ada)?
    │   └── Redirect → /{app}/profile
    └── Belum login?
        └── Tampilkan form login (notLogin.html via SSO iframe)
```

### `/{app}/profile`
```
User akses /{app}/profile
    ├── Sudah login (account_id ada)?
    │   └── authenticate('guest') → Tampilkan halaman profil
    └── Belum login?
        └── Redirect → /{app}/login
```

### `/{app}/signup`
```
User akses /{app}/signup
    ├── Sudah login (account_id ada)?
    │   └── Redirect → /{app}/profile
    └── Belum login?
        └── Tampilkan form signup (signup.html via SSO iframe)
```

### `/{app}/resetpass`
```
User akses /{app}/resetpass
    ├── Sudah login (account_id ada)?
    │   └── Redirect → /{app}/profile
    └── Belum login?
        └── Tampilkan form reset password (resetpass.html → SSO /gov2sso/spassword iframe)
```

### `/{app}/activate`
```
User akses /{app}/activate
    ├── Sudah login (account_id ada)?
    │   └── Redirect → /{app}/profile
    └── Belum login?
        └── Tampilkan form aktivasi akun (activate.html → SSO /gov2sso/signup?cmd=activation iframe)
```

### `/{app}/logout`
```
User akses /{app}/logout
    └── Reset session → Redirect ke SSO logout endpoint
```

## Route Configuration

Route didefinisikan di `core/config/route.xml` (default routes, berlaku untuk semua app):

```xml
<route>
    <method>GET</method>
    <uri>/{app}/login</uri>
    <handler>Gov2lib\loginHandler</handler>
</route>
<route>
    <method>GET</method>
    <uri>/{app}/profile</uri>
    <handler>Gov2lib\loginHandler</handler>
</route>
<route>
    <method>GET</method>
    <uri>/{app}/logout</uri>
    <handler>Gov2lib\loginHandler</handler>
</route>
<route>
    <method>GET</method>
    <uri>/{app}/signup</uri>
    <handler>Gov2lib\loginHandler</handler>
</route>
<route>
    <method>GET</method>
    <uri>/{app}/resetpass</uri>
    <handler>Gov2lib\loginHandler</handler>
</route>
<route>
    <method>GET</method>
    <uri>/{app}/activate</uri>
    <handler>Gov2lib\loginHandler</handler>
</route>
```

## Bagaimana Routing Bekerja

### 1. FastRoute Dispatch

URL `/{app}/profile` di-match oleh FastRoute. Parameter `{app}` berisi nama app (misal `home`).

### 2. loginHandler di route.php

```php
case "loginHandler":
    $controller = "Gov2lib\\login";
    if ($scriptID && $scriptID !== 'login' && empty($vars['cmd'])) {
        $vars['cmd'] = $scriptID;  // 'profile' → cmd='profile'
    }
break;
```

- URL `/{app}/login` → `scriptID = 'login'` → `cmd` tetap kosong → method `index()` dipanggil
- URL `/{app}/profile` → `scriptID = 'profile'` → `cmd = 'profile'` → method `profile()` dipanggil
- URL `/{app}/logout` → `scriptID = 'logout'` → `cmd = 'logout'` → method `logout()` dipanggil

### 3. Handler & Controller

- **Handler:** `Gov2lib\loginHandler` — extend `checkExist`, set `templateDir` ke `apps/{app}/view`
- **Controller:** `Gov2lib\login` — berisi logic login/profile/logout

### 4. Template Namespace

Karena `loginHandler` mengandung kata "Handler", method `content()` di `document.php` **tidak otomatis prepend namespace**. Template dari `apps/gov2login/view/` harus diakses dengan prefix `@gov2login/`:

```php
// BENAR — pakai namespace eksplisit
$self->content("@gov2login/profile.html");
$self->content("@gov2login/notLogin.html");

// SALAH — akan resolve ke core/template/general/profile.html
$self->content("profile.html");
```

Referensi: `document.php` method `content()` line 188:
```php
$callerModule = $caller[1] ?? '';
if ($callerModule !== 'document' && !str_contains($callerModule, 'Handler')) {
    $contentFile = "@{$callerModule}/{$contentFile}";
}
```

## Controller: Gov2lib\login

File: `core/lib/login.php`

### index() — Halaman Login

```php
public function index(): void
{
    global $self, $doc, $config, $pageID;

    // Sudah login → redirect ke profile
    if ($self->ses->val['account_id'] ?? false) {
        header("Location: /$pageID/profile");
        exit;
    }

    // Belum login → tampilkan form login
    $self->ses->authenticate('public');
    $doc->body("pageTitle", 'Silakan Login');
    $_SESSION['ssonode'] = trim((string) ($config->platform->ssonode ?? ''));
    $self->content("@gov2login/notLogin.html");
}
```

### signup() — Halaman Signup

```php
public function signup(): void
{
    global $self, $doc, $pageID;

    // Sudah login → redirect ke profile
    if ($self->ses->val['account_id'] ?? false) {
        header("Location: /$pageID/profile");
        exit;
    }

    $self->ses->authenticate('public');
    $doc->body("pageTitle", 'Gov 2.0 SSO Signup');
    $self->content("@gov2login/signup.html");
}
```

### resetpass() — Lupa Password

```php
public function resetpass(): void
{
    global $self, $doc, $pageID;

    // Sudah login → redirect ke profile
    if ($self->ses->val['account_id'] ?? false) {
        header("Location: /$pageID/profile");
        exit;
    }

    $self->ses->authenticate('public');
    $doc->body("pageTitle", 'Lupa Password');
    $self->content("@gov2login/resetpass.html");
    // resetpass.html → iframe ke SSONODE/gov2sso/spassword
}
```

### activate() — Aktivasi Akun

```php
public function activate(): void
{
    global $self, $doc, $pageID;

    // Sudah login → redirect ke profile
    if ($self->ses->val['account_id'] ?? false) {
        header("Location: /$pageID/profile");
        exit;
    }

    $self->ses->authenticate('public');
    $doc->body("pageTitle", 'Aktivasi Akun');
    $self->content("@gov2login/activate.html");
    // activate.html → iframe ke SSONODE/gov2sso/signup?cmd=activation
}
```

### profile() — Halaman Profil

```php
public function profile(): void
{
    global $self, $doc, $pageID;

    // Belum login → redirect ke login
    if (!($self->ses->val['account_id'] ?? false)) {
        header("Location: /$pageID/login");
        exit;
    }

    $self->ses->authenticate('guest');
    $doc->body("pageTitle", 'Profil');
    $self->content("@gov2login/profile.html");
}
```

### logout() — Proses Logout

```php
public function logout(): void
{
    global $config, $self;
    $self->ses->sesReset();
    // ... Keycloak token purge jika aktif ...
    header("Location: " . $config->platform->ssonode . $logoutpath . "?client={$_SERVER['SERVER_NAME']}");
    exit;
}
```

## Template Links

Semua link login/profile/logout harus menggunakan `{{ pageID }}`, bukan hardcode `gov2login`:

```html
<!-- Profile link -->
<a href="/{{ pageID }}/profile">{{ _SESSION['fullname'] }}</a>

<!-- Login link -->
<a href="/{{ pageID }}/login?type=gov2">Login</a>

<!-- Logout link -->
<a href="/{{ pageID }}/logout">Logout</a>

<!-- Signup link -->
<a href="/{{ pageID }}/signup">Signup</a>
```

### File yang mengandung link ini:
- `core/template/cube/cubeHeader.html` — header dropdown (profile, logout, login, signup)
- `apps/gov2login/view/layout.html` — navbar gov2login (profile, logout)
- `apps/gov2login/view/profile.html` — tombol logout di kartu profil

> **Catatan:** Parameter `?type=gov2` pada link login digunakan untuk bypass Keycloak dan langsung ke form login Gov2 SSO.

## Perbedaan dengan Akses Langsung /gov2login

| Aspek | `/{app}/login` | `/gov2login` |
|-------|---------------|-------------|
| Handler | `Gov2lib\loginHandler` | `gov2login\model\index` |
| Controller | `Gov2lib\login` | `App\gov2login\index` |
| Template dir | `apps/{app}/view` | `apps/gov2login/view` |
| Namespace | Perlu `@gov2login/` prefix | Otomatis (templateDir = gov2login) |
| URL di browser | `/{app}/login` (tersembunyi) | `/gov2login` (terekspos) |

Keduanya akhirnya merender template yang sama (`apps/gov2login/view/*.html`), tapi melalui jalur handler yang berbeda.

## Checklist Implementasi untuk App Baru

Tidak perlu konfigurasi tambahan — route `/{app}/login`, `/{app}/profile`, dan `/{app}/logout` sudah otomatis tersedia untuk semua app karena didefinisikan di `core/config/route.xml` (default routes).

Yang perlu dipastikan:
1. App punya `xml/route.xml` (agar route merging berjalan)
2. Link di template pakai `{{ pageID }}` bukan hardcode nama app
3. `config.*.xml` punya `ssonode` untuk redirect SSO

---

**Last Updated:** Maret 2026

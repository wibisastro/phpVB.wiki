# 19. Error Pages

Dokumentasi halaman error di phpVB — template, flow, dan cara kerjanya.

## Overview

phpVB menampilkan halaman error sesuai jenis kesalahan dengan HTTP status code standar. Semua error page Cube theme tampil dengan layout lengkap (sidebar, header, footer).

## HTTP Status Code dan Template

### 401 Unauthorized — Belum Login

| Error Internal | Kapan Muncul |
|---------------|-------------|
| `NotLogin` | User belum login |

Template `error401.html` siap pakai. Saat ini `NotLogin` masih menggunakan flow redirect ke login form (`document.php`), HTTP code 401 sudah dikirim.

### 403 Forbidden — Akses Ditolak

| Error Internal | Kapan Muncul |
|---------------|-------------|
| `Forbidden` | Akses pageID reserved (`doc`, `self`) |
| `Unauthorized` | Hak akses tidak mencukupi |

### 404 Not Found — Tidak Ditemukan

| Error Internal | Kapan Muncul |
|---------------|-------------|
| `RouterConfigFileNotExist` | App tidak punya `route.xml` |
| `ControllerClassNotExist` | Controller class tidak ditemukan |
| `RouteNotFound` | URL tidak match route terdaftar |
| `MethodNotExist` | Method tidak ada di controller |
| `FunctionNotExist` | Function handler tidak ditemukan |

### 409 Conflict — Data Duplikat

| Error Internal | Kapan Muncul |
|---------------|-------------|
| `AlreadyTagged` | Data sudah pernah di-tag/submit |

Belum punya template Cube khusus — menggunakan `errorBody.html`.

### 422 Unprocessable Entity — Validasi Gagal

| Error Internal | Kapan Muncul |
|---------------|-------------|
| `ErrToken` | Token tidak valid |
| `ErrKeyRequest` | API key request error |
| `ErrKeyResponse` | API key response error |
| `IlegalAudience` | JWT audience tidak sesuai |
| `InvalidDomain` | Domain tidak valid |
| `UnlistedDomain` | Domain tidak terdaftar |

### 500 Internal Server Error — Kesalahan Server

| Error Internal | Kapan Muncul |
|---------------|-------------|
| `UnConfiguredDomain` | Domain belum dikonfigurasi |
| `InvalidConfigFile` | Config XML corrupt |
| `ConfigFileNotExist` | File config tidak ada |
| `InvalidRouterConfigFile` | Router config XML corrupt |
| `DatabaseError` | Error query database |
| `DatabaseConnection` | Koneksi DB gagal |
| `CannotConnectDSN` | DSN tidak bisa connect |
| `DBLinkError` | DB link error |
| `DBQueryError` | DB query error |
| `NoDSNConfigFile` | File dsnSource.xml tidak ada |
| `InvalidDSNConfigFile` | File dsnSource.xml corrupt |
| `DSNEntryNotFound` | Entry DSN tidak ditemukan |
| `DSNShareFileNotExist` | File DSN share tidak ada |
| `InvalidDSNShareFile` | File DSN share corrupt |
| `TableConfigFileNotExist` | File dbTables.xml tidak ada |
| `InvalidTableConfigFile` | File dbTables.xml corrupt |
| `TableShareFileNotExist` | File table share tidak ada |
| `InvalidTableShareFile` | File table share corrupt |
| `SuperUserShareFileNotExist` | File superuser share tidak ada |
| `InvalidSuperuserShareFile` | File superuser share corrupt |

### 503 Service Unavailable — Layanan Tidak Tersedia

| Error Internal | Kapan Muncul |
|---------------|-------------|
| `Maintenance` | Sistem dalam pemeliharaan |
| `WrongTime` | Di luar jam operasional |
| `Closed` | Layanan ditutup sementara |

## Template Cube

Semua template berada di `core/template/cube/`. File lama di `general/` tetap ada sebagai fallback.

### error401.html — 401 Unauthorized

Belum aktif — `NotLogin` tetap menggunakan flow redirect ke login form (`document.php`). Template siap digunakan jika flow auth diubah nanti.

### error403.html — 403 Forbidden

```
403
Akses Ditolak
Anda tidak memiliki izin untuk mengakses halaman {pageID}.
[Kembali ke Beranda]
```

Trigger: akses pageID yang merupakan reserved name (`doc`, `self`).

### error404.html — 404 Not Found

Template unified untuk semua jenis "tidak ditemukan". Pesan otomatis menyesuaikan:

| Situasi | Pesan |
|---------|-------|
| App tidak ada | "Aplikasi **{pageID}** tidak tersedia atau belum dikonfigurasi." |
| Route salah | "Alamat `/path/salah` tidak tersedia di aplikasi **{pageID}**." |
| Method tidak ada | "Method `methodName()` tidak tersedia di aplikasi **{pageID}**." |
| Fallback | "Halaman yang Anda tuju tidak ditemukan." |

Tombol navigasi juga otomatis menyesuaikan:
- **App tidak ada** → "Kembali ke Beranda" (link ke `/`)
- **Route/method salah** → "Kembali ke {pageID}" (link ke `/{pageID}`)

### error422.html — 422 Unprocessable Entity

```
422
Data Tidak Valid
Permintaan tidak dapat diproses karena data tidak valid.
[Kembali]
```

Di stage non-prod, detail error ditampilkan.

### error500.html — 500 Internal Server Error

```
500
Kesalahan Server
Terjadi masalah konfigurasi pada server.
```

Di stage `dev` dan `local`, detail error ditampilkan. Di `prod`, hanya pesan umum.

### error503.html — 503 Service Unavailable

```
503
Layanan Tidak Tersedia
Sistem sedang dalam pemeliharaan / Di luar jam operasional / Layanan ditutup sementara.
[Kembali ke Beranda]
```

Pesan otomatis menyesuaikan berdasarkan jenis: `Maintenance`, `WrongTime`, atau `Closed`.

## Flow Error Handling

### 1. Exception di Route/Controller

```
route.php → throw Exception("RouteNotFound:/gov2instansi/instansiXX")
         → throw Exception("RouterConfigFileNotExist:apps/blabla/xml/route.xml")
```

### 2. Exception Handler

```php
// core/lib/document.php
$doc->exceptionHandler($e->getMessage());
// → split "ErrorCode:ErrorMessage" → $doc->error['ErrorCode'] = 'ErrorMessage'
```

### 3. Template Selection + HTTP Status

```php
// core/init/template.php (ringkasan)
if ($doc->error['NotLogin'])          → 401
if ($doc->error['Forbidden'] || ...)  → 403, error403.html
if ($doc->error['RouteNotFound'] ...) → 404, error404.html
if ($doc->error['AlreadyTagged'])     → 409
if ($doc->error['ErrToken'] || ...)   → 422, error422.html
if ($doc->error['DatabaseError'] ...) → 500, error500.html
if ($doc->error['Maintenance'] || ..) → 503, error503.html
else                                  → errorBody.html
```

### 4. Twig Template Resolution

Template dicari berurutan di:
1. `core/template/cube/` — Cube theme (prioritas)
2. `core/template/bootstrap/`
3. `core/template/general/` — Fallback lama

Template Cube otomatis diprioritaskan.

## File Template

| File | Lokasi | HTTP | Keterangan |
|------|--------|------|-----------|
| `error401.html` | `cube/` | 401 | Unauthorized (siap pakai, belum aktif) |
| `error403.html` | `cube/` | 403 | Forbidden — akses ditolak |
| `error404.html` | `cube/` | 404 | Not Found — unified (app/route/method) |
| `error422.html` | `cube/` | 422 | Unprocessable Entity — validasi gagal |
| `error500.html` | `cube/` | 500 | Internal Server Error — config/database |
| `error503.html` | `cube/` | 503 | Service Unavailable — maintenance |
| `errorBody.html` | `general/` | — | Layout error umum (legacy fallback) |
| `errorMessage.html` | `cube/` | — | Komponen pesan error (Bootstrap alert) |
| `error402.html` | `general/` | — | Legacy — tidak dipakai lagi |

## README sebagai Landing Page

Setiap app bisa punya `README.md` yang di-render sebagai landing page. Pattern di controller:

```php
function index() {
    global $self, $doc;
    $doc->body("pageTitle", "Nama App");

    $readmePath = __DIR__ . '/README.md';
    if (file_exists($readmePath)) {
        $doc->body("readmeHtml", \Gov2lib\markdown::renderFile($readmePath));
        $self->content();
    } else {
        $doc->baseBody = "error404.html";
    }
}
```

Template view (`view/index.html`):

```twig
<div class="p-4">
  {% if readmeHtml %}
    <div class="readme-content">
      {{ readmeHtml|raw }}
    </div>
  {% else %}
    <p class="text-muted">Tidak ada README.md</p>
  {% endif %}
</div>
```

### App yang Pakai Pola README

| App | README | Landing Page |
|-----|--------|-------------|
| `home` | `apps/home/README.md` | Render README |
| `components` | `apps/components/README.md` | Render README |
| `gov2instansi` | `apps/gov2instansi/README.md` | Render README |

App lain (`gov2login`, `gov2option`, `gov2pipe`, `gov2survey`) punya logic spesifik di `index()` — README ada sebagai dokumentasi tapi tidak di-render di landing page.

## Membuat Error Page Baru

Template error Cube theme extends `cubeLayout.html` dan override block `content`:

```twig
{% extends "cubeLayout.html" %}

{% block head %}
    {{ parent() }}
    {% include('cubeHead.html') %}
{% endblock %}

{% block header %}
    {% include('cubeHeader.html') %}
{% endblock %}

{% block pagetitle %}{% endblock %}
{% block notification %}{% endblock %}

{% block sidebar %}
    {% for item in sidebars %}
       {% include[item,'cubeMissingFile.html'] %}
    {% endfor %}
{% endblock %}

{% block content %}
<div class="d-flex align-items-center justify-content-center" style="min-height: 60vh;">
  <div class="text-center">
    <h1 class="display-1 fw-bold text-muted">KODE</h1>
    <h4 class="fw-semibold mb-2">Judul Error</h4>
    <p class="text-muted mb-4">Deskripsi error.</p>
    <a href="/" class="btn btn-primary">Kembali</a>
  </div>
</div>
{% endblock %}

{% block footer %}
    {% include('cubeFooter.html') %}
{% endblock %}

{% block js %}
    {{ parent() }}
{% endblock %}
```

Variabel Twig yang tersedia di error template:
- `{{ pageID }}` — nama app
- `{{ errors }}` — array error (`errors.RouteNotFound`, `errors.MethodNotExist`, dll)
- `{{ STAGE }}` — stage environment (`local`, `dev`, `prod`)
- Semua variabel standar layout (sidebars, SSONODE, dll)

# 19. Error Pages

Dokumentasi halaman error di phpVB — template, flow, dan cara kerjanya.

## Overview

phpVB menampilkan halaman error sesuai jenis kesalahan dengan HTTP status code standar. Semua error page Cube theme tampil dengan layout lengkap (sidebar, header, footer).

## HTTP Status Code dan Template

| HTTP | Template | Error Internal | Kapan Muncul |
|------|----------|---------------|-------------|
| **401** | `error401.html` | — | Belum login (siap pakai, belum aktif) |
| **403** | `error403.html` | `Forbidden` | Akses pageID reserved (`doc`, `self`) |
| **404** | `error404.html` | `RouterConfigFileNotExist` | App tidak punya `route.xml` |
| **404** | `error404.html` | `ControllerClassNotExist` | Controller class tidak ditemukan |
| **404** | `error404.html` | `RouteNotFound` | URL tidak match route terdaftar |
| **404** | `error404.html` | `MethodNotExist` | Method tidak ada di controller |
| **500** | `error500.html` | `UnConfiguredDomain` | Domain belum dikonfigurasi |
| **500** | `error500.html` | `InvalidConfigFile` | Config XML corrupt |
| **500** | `error500.html` | `ConfigFileNotExist` | File config tidak ada |
| — | `errorBody.html` | `NotLogin` | User belum login (redirect ke login form) |
| — | `errorBody.html` | Lainnya | Error umum |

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

### error500.html — 500 Internal Server Error

```
500
Kesalahan Server
Terjadi masalah konfigurasi pada server.
```

Di stage `dev` dan `local`, detail error ditampilkan. Di `prod`, hanya pesan umum.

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
// core/init/template.php
if ($doc->error['Forbidden']) {
    http_response_code(403);
    $doc->baseBody = "error403.html";
} else if ($doc->error['RouterConfigFileNotExist'] || $doc->error['ControllerClassNotExist']
        || $doc->error['RouteNotFound'] || $doc->error['MethodNotExist']) {
    http_response_code(404);
    $doc->baseBody = "error404.html";
} else if ($doc->error['UnConfiguredDomain'] || $doc->error['InvalidConfigFile']
        || $doc->error['ConfigFileNotExist']) {
    http_response_code(500);
    $doc->baseBody = "error500.html";
} else {
    $doc->baseBody = "errorBody.html";
}
```

### 4. Twig Template Resolution

Template dicari berurutan di:
1. `core/template/cube/` — Cube theme (prioritas)
2. `core/template/bootstrap/`
3. `core/template/general/` — Fallback lama

Template Cube otomatis diprioritaskan.

## File Template

| File | Lokasi | Keterangan |
|------|--------|-----------|
| `error401.html` | `cube/` | 401 — belum aktif |
| `error403.html` | `cube/` | 403 — Forbidden |
| `error404.html` | `cube/` | 404 — unified not found |
| `error500.html` | `cube/` | 500 — server error |
| `errorBody.html` | `general/` | Layout error umum (legacy) |
| `errorMessage.html` | `cube/` | Komponen pesan error (Bootstrap alert) |
| `error402.html` | `general/` | Legacy — tidak dipakai lagi |
| `error404.html` | `general/` | Legacy fallback |
| `error500.html` | `general/` | Legacy fallback |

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

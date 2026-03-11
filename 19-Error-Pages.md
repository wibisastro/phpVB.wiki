# 19. Error Pages

Dokumentasi halaman error di phpVB — template, flow, dan cara kerjanya.

## Overview

phpVB menampilkan halaman error sesuai jenis kesalahan. Semua error page versi Cube theme tampil dengan layout lengkap (sidebar, header, footer).

## Jenis Error dan Template

| Error | Template | Kapan Muncul |
|-------|----------|-------------|
| `Forbidden` | `error402.html` | Akses pageID reserved (`doc`, `self`) |
| `RouterConfigFileNotExist` | `error404.html` | App tidak punya `route.xml` |
| `ControllerClassNotExist` | `error404.html` | Controller class tidak ditemukan |
| `RouteNotFound` | `errorRouteNotFound.html` | URL tidak match route yang terdaftar |
| `MethodNotExist` | `errorRouteNotFound.html` | Method tidak ada di controller |
| `UnConfiguredDomain` | `error500.html` | Domain belum dikonfigurasi |
| `InvalidConfigFile` | `error500.html` | Config XML corrupt |
| `ConfigFileNotExist` | `error500.html` | File config tidak ada |
| `NotLogin` | `errorBody.html` | User belum login |
| Lainnya | `errorBody.html` | Error umum |

## Template Cube

### error404.html — Aplikasi Tidak Ditemukan

Ditampilkan ketika app tidak tersedia (belum ada folder atau belum punya konfigurasi).

```
404
Aplikasi Tidak Ditemukan
Aplikasi {pageID} tidak tersedia atau belum dikonfigurasi.
[Kembali ke Beranda]
```

**File:** `core/template/cube/error404.html`

Contoh trigger:
- `https://domain.com/appyangtidakada`
- App ada tapi tidak punya `apps/{app}/xml/route.xml`

### errorRouteNotFound.html — Route Tidak Ditemukan

Ditampilkan ketika app ada tapi URL/method tidak ditemukan di dalam app tersebut.

```
404
Route Tidak Ditemukan
Alamat /gov2instansi/instansiXX tidak tersedia di aplikasi gov2instansi.
[Kembali ke gov2instansi]
```

**File:** `core/template/cube/errorRouteNotFound.html`

Pesan spesifik per jenis:
- **RouteNotFound:** Menampilkan alamat URL yang tidak tersedia
- **MethodNotExist:** Menampilkan nama method yang tidak tersedia

Tombol navigasi mengarah **kembali ke app** (bukan beranda), karena user sudah berada di app yang benar.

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

### 3. Template Selection

```php
// core/init/template.php
if ($doc->error['RouterConfigFileNotExist'] || $doc->error['ControllerClassNotExist']) {
    $doc->baseBody = "error404.html";
} else if ($doc->error['RouteNotFound'] || $doc->error['MethodNotExist']) {
    $doc->baseBody = "errorRouteNotFound.html";
}
```

### 4. Twig Template Resolution

Template dicari berurutan di:
1. `core/template/cube/` ← Cube theme (prioritas)
2. `core/template/bootstrap/`
3. `core/template/general/` ← Fallback lama

Karena `error404.html` dan `errorRouteNotFound.html` ada di folder `cube/`, otomatis dipakai.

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

Jika `README.md` tidak ada, halaman menampilkan error 404 Cube theme.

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
- Semua variabel standar layout (sidebars, SSONODE, STAGE, dll)

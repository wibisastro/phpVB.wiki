# Layout Guide — Cube Theme

Dokumentasi lengkap layout Cube theme: semua area, Twig block, dan komponen yang membentuk halaman phpVB.

## Arsitektur File

| File | Peran |
|------|-------|
| `core/template/cube/cubeLayout.html` | Layout master — HTML skeleton + semua `{% block %}` |
| `core/template/cube/cubeHead.html` | `<head>` — meta, CSS, JS, fonts |
| `core/template/cube/cubeHeader.html` | Header bar (topbar) |
| `core/template/cube/cubeSideNav.html` | Sidebar menu default |
| `core/template/cube/cubeFooter.html` | Footer |
| `public/cube/js/custom.js` | Sidebar toggle, tooltip/popover init |
| `public/cube/css/main.min.css` | Theme CSS (Bootstrap 5 + custom) |

Template engine: **Twig**. Semua file di `core/template/cube/` di-resolve otomatis oleh `core/init/template.php`.

---

## Visual Overview

<div style="border:2px solid #333; border-radius:8px; padding:8px; font-family:sans-serif; font-size:13px; max-width:720px; background:#f8f9fa">
  <div style="text-align:center; color:#666; font-size:11px; margin-bottom:6px">cubeLayout.html</div>
  <div style="display:flex; gap:4px">
    <!-- Sidebar -->
    <div style="width:180px; min-width:180px; border:2px solid #5b4fb9; border-radius:6px; padding:8px; background:#f0eef9">
      <div style="background:#5b4fb9; color:#fff; border-radius:4px; padding:6px 8px; font-weight:600; font-size:12px; margin-bottom:8px">
        phpVB<br><span style="font-size:10px; font-weight:400">app-brand</span>
      </div>
      <div style="border:1px dashed #5b4fb9; border-radius:4px; padding:6px; font-size:11px; color:#5b4fb9; min-height:200px">
        {% block sidebar %}<br>
        <span style="font-size:10px; color:#888">cubeSideNav.html</span>
        <div style="margin-top:8px; font-size:11px; color:#333">
          - Dashboard<br>- Instansi<br>- Pengaturan
        </div>
      </div>
    </div>
    <!-- App Container -->
    <div style="flex:1; display:flex; flex-direction:column; gap:4px">
      <!-- Header -->
      <div style="border:2px solid #e67e22; border-radius:6px; padding:8px; background:#fef5ec; font-size:11px">
        <strong style="color:#e67e22">{% block header %}</strong> — cubeHeader.html<br>
        <span style="color:#888">Toggle | Bell | Home | Breadcrumb | Instansi | User</span>
      </div>
      <!-- Notification -->
      <div style="border:1px dashed #999; border-radius:4px; padding:4px 8px; font-size:10px; color:#999; background:#fff">
        {% block notification %} <span style="color:#bbb">— kosong</span>
      </div>
      <!-- Page Title -->
      <div style="border:1px dashed #999; border-radius:4px; padding:4px 8px; font-size:10px; color:#999; background:#fff">
        {% block pagetitle %} <span style="color:#bbb">— hidden jika className == 'index'</span>
      </div>
      <!-- Content -->
      <div style="border:2px solid #27ae60; border-radius:6px; padding:12px 8px; background:#eafaf1; font-size:11px; flex:1; min-height:120px">
        <strong style="color:#27ae60">{% block content %}</strong><br>
        <span style="color:#888">Area utama konten app (app-body)</span>
      </div>
      <!-- Footer -->
      <div style="border:2px solid #7f8c8d; border-radius:6px; padding:6px 8px; background:#f4f4f4; font-size:11px">
        <strong style="color:#7f8c8d">{% block footer %}</strong> — cubeFooter.html<br>
        <span style="color:#aaa">&copy; Cyber Gov Labs | Powered by phpVB</span>
      </div>
    </div>
  </div>
  <!-- Side Panel -->
  <div style="margin-top:6px; border:2px solid #2980b9; border-radius:6px; padding:6px 8px; background:#eaf2f8; font-size:11px">
    <strong style="color:#2980b9">Side Panel Offcanvas</strong> (offcanvas-end, di dalam #app)<br>
    <span style="color:#555">- instansi &rarr; cube-instansi.vue &nbsp;&nbsp; - pengaturan &rarr; cube-menu-settings.vue</span>
  </div>
</div>

---

## 1. Head — `{% block head %}`

**File:** `cubeHead.html`

Block `head` ada di dalam `<head>` tag di `cubeLayout.html`. Default content:

### Meta & Title

```html
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>{{ pageTitle }} - phpVB</title>
```

### Favicon

Dinamis berdasarkan `pageID`:
- App sidalih (`dpdraft2`, `boardsidalih`, dll) → `logo-sidalih.png`
- App lainnya → `logo-krisna.png`

### CSS (urutan load)

| # | CSS | Keterangan |
|---|-----|------------|
| 1 | `cube/fonts/bootstrap-icons.min.css` | Icon set utama |
| 2 | `cube/css/main.min.css` | Cube theme (sudah include Bootstrap 5) |
| 3 | `cube/js/overlay-scroll/OverlayScrollbars.min.css` | Custom scrollbar sidebar |
| 4 | `css/bootstrap-vue.min.css` | BootstrapVue compat |
| 5 | Handsontable CSS (CDN) | Spreadsheet |
| 6 | Google Fonts: Poppins, Source Serif 4 | Body + page-title |
| 7 | Font Awesome 4.7 + Material Design Icons | Legacy support |

### Inline Style

```css
.saas-frame iframe { width: 100%; min-height: 80vh; border: 0; }
body { font-family: 'Poppins', sans-serif; }
.page-title { font-family: 'Source Serif 4', serif; }
```

### JavaScript (urutan load)

| # | Script | Keterangan |
|---|--------|------------|
| 1 | Vue 2.6.11 | Framework utama |
| 2 | `bootstrap-vue.min.js` | Vue + BS5 binding |
| 3 | `httpVueLoader.js` | Load `.vue` SFC via HTTP |
| 4 | `axios.min.js` + baseURL config | HTTP client |
| 5 | `vue-scrollto.js` | Scroll animation |
| 6 | `gov2form.js` | Form utilities |
| 7 | `iframeResizer.min.js` | Auto-resize iframe |
| 8 | Handsontable (CDN) | Spreadsheet |
| 9 | Chart.js 2.9.3 (CDN) | Charts |
| 10 | Lodash 4.17 (CDN) | Utility |
| 11 | Sortable + Vue.Draggable (CDN) | Drag-and-drop |
| 12 | jQuery (lokal) | Untuk Cube sidebar JS |
| 13 | `bootstrap.bundle.min.js` | BS5 JS |
| 14 | OverlayScrollbars | Custom scrollbar |

### Axios Config

```js
axios.defaults.baseURL = "{protocol}://{SERVER_NAME}";
// Interceptor: relative URL di-prefix dengan "/"
```

### EventBus

```js
const eventBus = new Vue();
```

Global Vue instance untuk komunikasi antar-komponen yang tidak parent-child.

---

## 2. Sidebar

**Container:** `<nav id="sidebar" class="sidebar-wrapper">` di `cubeLayout.html`

### App Brand

```html
<div class="app-brand p-3 my-2">
  <a href="https://{SERVER_NAME}">
    <img src="{webroot}/cube/images/logo-krisna2.png" style="max-height:40px" />
    <span class="fw-bold fs-5" style="font-family:'Courier New'">phpVB</span>
  </a>
</div>
```

Logo + nama app di atas sidebar. Selalu tampil.

### Menu — `{% block sidebar %}`

**Default content:** `cubeSideNav.html`

```html
<ul class="sidebar-menu">
  <li class="active current-page">
    <a href="https://{SERVER_NAME}">
      <i class="bi bi-bar-chart-line"></i>
      <span class="menu-text">Dashboard</span>
    </a>
  </li>
  {% if _SESSION['account_id'] %}
  <li>
    <a href="/gov2instansi/instansi">
      <i class="bi bi-building"></i>
      <span class="menu-text">Instansi</span>
    </a>
  </li>
  <li>
    <a href="#" onclick="openSidePanel('pengaturan')">
      <i class="bi bi-gear"></i>
      <span class="menu-text">Pengaturan</span>
    </a>
  </li>
  {% endif %}
</ul>
```

**Cara override per-app:**

App bisa punya sidebar sendiri via `setDefaultNav('menu.xml')`:

```php
// di controller app
$self->take('components', 'gov2nav', 'setDefaultNav', 'menu.xml');
```

Ini load `apps/{appID}/xml/menu.xml` (atau `menu.dev.xml` sesuai STAGE) dan render sebagai sidebar menu. **Penting:** harus pass filename — tanpa parameter fallback ke core menu.

### Sidebar Toggle & Pin

Dikelola oleh `cube/js/custom.js`:

| Tombol | Class | Fungsi |
|--------|-------|--------|
| Hamburger (`bi-list`) | `.toggle-sidebar` | Toggle `.page-wrapper.toggled` — collapse/expand sidebar |
| Pin (`bi-layout-sidebar`) | `.pin-sidebar` | Toggle `.page-wrapper.pinned` — sidebar tetap terbuka saat hover |

State toggle di-persist via `localStorage('sidebarToggled')`. Submenu terbuka juga di-persist via `localStorage('openSubmenu')`.

### Submenu (Treeview)

Sidebar mendukung nested submenu via class `.treeview-menu`:

```html
<li>
  <a href="#"><i class="bi bi-folder"></i><span class="menu-text">Parent</span></a>
  <ul class="treeview-menu">
    <li><a href="/path">Child Item</a></li>
  </ul>
</li>
```

Animasi slide (300ms) + state persistence di `custom.js`.

### Responsivitas

- **Desktop (≥768px):** Sidebar visible, bisa di-toggle/pin
- **Mobile (<768px):** Sidebar hidden, muncul sebagai overlay saat toggle
- Resize ke ≥768px otomatis remove class `toggled`; resize ke <768px remove class `pinned`

---

## 3. Header (Topbar) — `{% block header %}`

**File:** `cubeHeader.html`

**Container:** `<div class="app-header d-flex align-items-center">`

### Visual Layout

**Desktop (≥992px, logged in):**

<div style="max-width:720px; border:2px solid #e67e22; border-radius:8px; background:#fef5ec; padding:10px 12px; font-family:sans-serif; font-size:13px; display:flex; align-items:center; gap:12px">
  <div style="display:flex; gap:4px; border-right:1px solid #ddd; padding-right:10px">
    <span style="background:#eee; border-radius:4px; padding:4px 6px; font-size:16px" title="toggle-sidebar">&#9776;</span>
    <span style="background:#eee; border-radius:4px; padding:4px 6px; font-size:14px" title="pin-sidebar">&#8862;</span>
  </div>
  <div style="border-right:1px solid #ddd; padding-right:10px; position:relative">
    <span style="font-size:16px" title="notifikasi">&#128276;</span>
    <span style="position:absolute; top:-4px; right:6px; background:#dc3545; color:#fff; border-radius:50%; font-size:9px; padding:1px 4px">3</span>
  </div>
  <div style="border-right:1px solid #ddd; padding-right:10px">
    <span style="color:#5b4fb9; font-size:16px" title="home">&#8962;</span>
  </div>
  <div style="flex:1; color:#888; font-size:12px">
    <span style="color:#333">Home</span> / <span style="color:#333">App</span> / <span style="color:#5b4fb9">Page</span>
  </div>
  <div style="display:flex; align-items:center; gap:6px; background:#f0eef9; border-radius:20px; padding:4px 12px; border-right:1px solid #ddd">
    <span style="font-size:14px">&#127963;</span>
    <span style="font-size:12px; max-width:140px; overflow:hidden; white-space:nowrap; text-overflow:ellipsis">Kementerian XYZ</span>
  </div>
  <div style="display:flex; align-items:center; gap:6px">
    <span style="font-size:12px; color:#333">Nama User</span>
    <span style="background:#d4cfef; color:#5b4fb9; font-weight:700; border-radius:50%; width:28px; height:28px; display:flex; align-items:center; justify-content:center; font-size:13px">N</span>
  </div>
</div>
<div style="font-size:11px; color:#888; max-width:720px; display:flex; gap:8px; margin-top:2px; padding:0 12px">
  <span>(1) Toggle</span>
  <span>(2) Notifikasi</span>
  <span>(3) Home</span>
  <span>(4) Breadcrumb</span>
  <span>(5) Instansi</span>
  <span>(6) User Dropdown</span>
</div>

<br>

**Mobile (<992px, logged in):**

<div style="max-width:420px; border:2px solid #e67e22; border-radius:8px; background:#fef5ec; padding:8px 10px; font-family:sans-serif; font-size:13px; display:flex; align-items:center; gap:8px">
  <div style="display:flex; gap:4px; border-right:1px solid #ddd; padding-right:8px">
    <span style="background:#eee; border-radius:4px; padding:4px 6px; font-size:14px">&#9776;</span>
    <span style="background:#eee; border-radius:4px; padding:4px 6px; font-size:12px">&#8862;</span>
  </div>
  <div style="border-right:1px solid #ddd; padding-right:8px; position:relative">
    <span style="font-size:14px">&#128276;</span>
    <span style="position:absolute; top:-4px; right:4px; background:#dc3545; color:#fff; border-radius:50%; font-size:8px; padding:1px 3px">3</span>
  </div>
  <div style="flex:1; text-align:center">
    <span style="background:#5b4fb9; color:#fff; border-radius:4px; padding:2px 8px; font-size:11px; font-weight:600">LOGO</span>
  </div>
  <div style="border-left:1px solid #ddd; padding-left:8px">
    <span style="font-size:14px">&#127963;</span>
  </div>
  <div>
    <span style="background:#d4cfef; color:#5b4fb9; font-weight:700; border-radius:50%; width:26px; height:26px; display:flex; align-items:center; justify-content:center; font-size:12px">N</span>
  </div>
</div>
<div style="font-size:11px; color:#888; max-width:420px; display:flex; gap:8px; margin-top:2px; padding:0 10px">
  <span>(1)</span> <span>(2)</span> <span>(2a) Logo</span> <span>(5) icon</span> <span>(6) avatar</span>
</div>

<br>

**Guest (belum login):**

<div style="max-width:720px; border:2px solid #e67e22; border-radius:8px; background:#fef5ec; padding:10px 12px; font-family:sans-serif; font-size:13px; display:flex; align-items:center; gap:12px">
  <div style="display:flex; gap:4px; border-right:1px solid #ddd; padding-right:10px">
    <span style="background:#eee; border-radius:4px; padding:4px 6px; font-size:16px">&#9776;</span>
    <span style="background:#eee; border-radius:4px; padding:4px 6px; font-size:14px">&#8862;</span>
  </div>
  <div style="border-right:1px solid #ddd; padding-right:10px">
    <span style="color:#5b4fb9; font-size:16px">&#8962;</span>
  </div>
  <div style="flex:1; color:#888; font-size:12px">
    <span style="color:#333">Home</span> / <span style="color:#5b4fb9">Page</span>
  </div>
  <div style="display:flex; gap:6px">
    <span style="border:1px solid #5b4fb9; color:#5b4fb9; border-radius:4px; padding:3px 10px; font-size:12px">Signup</span>
    <span style="background:#5b4fb9; color:#fff; border-radius:4px; padding:3px 10px; font-size:12px">Login</span>
  </div>
</div>
<div style="font-size:11px; color:#888; max-width:720px; display:flex; gap:8px; margin-top:2px; padding:0 12px">
  <span>(1) Toggle</span>
  <span>(3) Home</span>
  <span>(4) Breadcrumb</span>
  <span>(6a) Signup / Login</span>
</div>

### Komponen Header

#### (1) Sidebar Toggle

| | |
|---|---|
| **Icon** | `bi-list` (hamburger) + `bi-layout-sidebar` (pin) |
| **Visibility** | Selalu tampil |
| **Baris** | `cubeHeader.html:1–9` |

#### (2) Notifikasi

| | |
|---|---|
| **Icon** | `bi-bell` + badge `bg-danger` |
| **Visibility** | Login only — **saat ini di-hidden dengan `d-none`** (placeholder, belum ada backend) |
| **Baris** | `cubeHeader.html:12–21` |
| **Badge** | `position-absolute`, angka hardcoded "3" |

> **Catatan:** Bell sudah di-hidden di code. Jangan hapus — akan diaktifkan nanti.

#### (2a) App Brand SM (Logo Mobile)

| | |
|---|---|
| **Element** | `<img>` logo `logo-krisna2.png` |
| **Visibility** | `d-lg-none` — hanya mobile |
| **Baris** | `cubeHeader.html:23–29` |
| **Fungsi** | Pengganti breadcrumb di layar kecil |

#### (3) Home Button

| | |
|---|---|
| **Icon** | `bi-house` |
| **Visibility** | `d-none d-lg-flex` — hanya desktop |
| **Baris** | `cubeHeader.html:31–35` |
| **Style** | Warna `#5b4fb9` (primary Cube), bg putih |

#### (4) Breadcrumb

| | |
|---|---|
| **Element** | Vue component `<gov2navbreadcrumb>` |
| **Visibility** | `d-none d-lg-flex` — hanya desktop |
| **Baris** | `cubeHeader.html:37–41` |
| **Data** | Fetch dari `/components/gov2nav/breadcrumb/{pageID}/{className}` |

#### (5) Instansi Indicator

| | |
|---|---|
| **Icon** | `bi-building` + teks nama instansi |
| **ID** | `topbarUnitKerja` |
| **Visibility** | Login only. Teks: `d-none d-lg-inline` (desktop), icon: selalu |
| **Baris** | `cubeHeader.html:49–64` |
| **Klik** | `openSidePanel('instansi')` → buka offcanvas instansi |
| **Tooltip** | `data-bs-toggle="tooltip"` — nama lengkap instansi |
| **Teks truncate** | `max-width:200px` + `text-truncate` |
| **Update dinamis** | `updateTopbar()` di `cube-instansi.vue` |

#### (6) User Dropdown

| | |
|---|---|
| **Element** | BS5 dropdown `data-bs-toggle="dropdown"` |
| **ID** | `userSettings` |
| **Visibility** | Login only. Nama: `d-lg-block d-none` (desktop), avatar: selalu |
| **Baris** | `cubeHeader.html:68–100` |
| **Avatar** | Huruf pertama `_SESSION['fullname']`, class `bg-primary-subtle text-primary` |
| **Menu items** | Profile (link + role), Pengaturan (`openSidePanel`), Logout (`btn-danger`) |

#### (6a) Signup / Login Buttons (Guest)

| | |
|---|---|
| **Visibility** | Guest only (menggantikan user dropdown) |
| **Baris** | `cubeHeader.html:91–97` |
| **Signup** | `btn-outline-primary` → `/{pageID}/signup` |
| **Login** | `btn-primary` → `/{pageID}/login?type=gov2` |

### Responsivitas Header

Breakpoint utama: **`lg` = 992px** (Bootstrap 5).

| Komponen | Desktop (≥992px) | Mobile (<992px) |
|----------|-----------------|-----------------|
| Sidebar Toggle | Tampil | Tampil |
| Notifikasi | *(hidden)* | *(hidden)* |
| App Brand SM | Hidden | Tampil (logo) |
| Home | Tampil (icon) | Hidden |
| Breadcrumb | Tampil | Hidden |
| Instansi | Icon + teks | Icon only |
| User | Avatar + nama | Avatar only |

---

## 4. Content Area

### Notification — `{% block notification %}`

Tepat di bawah header, sebelum page title. Default kosong — dipakai app untuk flash message atau alert.

### Page Title — `{% block pagetitle %}`

```html
{% if className != 'index' %}
<div class="px-3 mb-2">
  {% block pagetitle %} {% endblock %}
</div>
{% endif %}
```

Hanya tampil jika `className != 'index'` (halaman selain landing page). Wrapper: `px-3 mb-2`. Font: `Source Serif 4` via class `.page-title`.

### Content — `{% block content %}`

```html
<div class="app-body">
  {% block content %} {% endblock %}
</div>
```

Area utama. Semua konten app masuk di sini. Tidak ada padding bawaan dari `app-body` — app atur sendiri.

---

## 5. Footer — `{% block footer %}`

**File:** `cubeFooter.html`

```html
<div class="app-footer">
  <span class="small">&copy; Cyber Gov Labs | Powered by phpVB</span>
</div>
```

Footer minimal. Selalu tampil di bawah content.

---

## 6. Side Panel (Offcanvas)

**Lokasi:** Di dalam `#app` div, setelah `main-container`, sebelum closing `</div>` page-wrapper.

**Penting:** Offcanvas HARUS di dalam `#app` agar Vue component bisa render.

### Struktur

```html
<div class="offcanvas offcanvas-end" id="sidePanelOffcanvas">
  <div class="offcanvas-header border-bottom py-2">
    <h6 id="sidePanelLabel"></h6>
    <button class="btn-close" data-bs-dismiss="offcanvas"></button>
  </div>
  <div class="offcanvas-body p-0">
    <div id="sidePanel-instansi">        <!-- display:block (default) -->
      <cube-instansi></cube-instansi>
    </div>
    <div id="sidePanel-pengaturan" style="display:none">
      <cube-menu-settings></cube-menu-settings>
    </div>
  </div>
</div>
```

### `openSidePanel(view)` — Global Function

```js
window.openSidePanel = function(view) {
  // 1. Toggle display: tampilkan panel yang diminta, sembunyikan lainnya
  // 2. Update title (sidePanelLabel) dengan icon + nama
  // 3. Buka offcanvas via bootstrap.Offcanvas.getOrCreateInstance()
};
```

Mekanisme: **pure DOM toggle** (`display:none`), bukan Vue reactivity. Ini sengaja karena `{% block js %}` override issue — lihat [Side Panel & Instansi](16-UnitKerja).

### Panel Views

| View | Trigger | Title | Vue Component |
|------|---------|-------|---------------|
| `instansi` | Klik topbar instansi / sidebar Instansi | `<i class="bi-building"> Instansi` | `cube-instansi.vue` |
| `pengaturan` | Klik "Pengaturan" di dropdown/sidebar | `<i class="bi-gear"> Pengaturan` | `cube-menu-settings.vue` |

---

## 7. Vue Instance & Component Registration

**Lokasi:** Bagian bawah `cubeLayout.html`

```js
window.__vueApp = new Vue({
  el: '#app',
  components: {
    'cube-menu-settings': httpVueLoader('.../cube-menu-settings.vue'),
    'cube-instansi': httpVueLoader('.../cube-instansi.vue'),
    'gov2navbreadcrumb': httpVueLoader('.../gov2navbreadcrumb.vue'),
    // + komponen dari app via $doc->component()
  },
});
```

### Default Components (selalu ada)

| Tag | File | Dipakai di |
|-----|------|------------|
| `cube-menu-settings` | `apps/gov2option/vue/cube-menu-settings.vue` | Side panel pengaturan |
| `cube-instansi` | `apps/gov2option/vue/cube-instansi.vue` | Side panel instansi |
| `gov2navbreadcrumb` | `apps/components/vue/gov2navbreadcrumb.vue` | Header breadcrumb |

### App Components

App register komponen tambahan via controller:

```php
$doc->component('gov2option');  // register semua Vue file dari gov2option
```

Twig loop `{% for component in components %}` render tag → httpVueLoader pairs.

### Custom httpVueLoader Handler — `{% block customVueLoader %}`

Override handler `httpVueLoader.httpRequest` untuk:
1. Coba load dari path app lokal (`/{appID}/vue/{component}.vue`)
2. Cek apakah response adalah Vue SFC (`startsWith('<template')` dll)
3. Jika bukan SFC (misal HTML error page), fallback ke URL original

Block ini bisa di-override per-app jika perlu behavior berbeda.

---

## 8. Script Loading Order

Urutan script di bagian bawah `cubeLayout.html` (setelah `</div>` page-wrapper):

| # | Script | Keterangan |
|---|--------|------------|
| 1 | Sidebar localStorage restore | Restore state toggle sidebar |
| 2 | `{% block customVueLoader %}` | httpVueLoader custom handler |
| 3 | `new Vue({...})` | Inisialisasi Vue instance |
| 4 | `{% block externalJS %}` | Slot untuk JS tambahan per-app |
| 5 | `openSidePanel()` | Global function side panel |
| 6 | `cube/js/custom.js` | Sidebar toggle/pin + tooltip/popover init |
| 7 | iFrameResize guard | Auto-resize iframe jika ada `.saas-frame iframe` |

### `{% block js %}`

**Di dalam** `new Vue({...})`. App bisa override untuk tambah `data`, `methods`, `mounted`, dll — tapi **harus include** `el: '#app'` dan semua default components.

### `{% block externalJS %}`

Slot kosong setelah Vue init. Untuk load script tambahan yang perlu jalan setelah Vue siap.

---

## 9. Twig Block Summary

| Block | Default Content | Override? | Keterangan |
|-------|----------------|-----------|------------|
| `head` | `cubeHead.html` | Jarang | Meta, CSS, JS |
| `sidebar` | `cubeSideNav.html` | Ya, via `setDefaultNav()` | Menu sidebar |
| `header` | `cubeHeader.html` | Jarang | Topbar |
| `notification` | *(kosong)* | Ya | Flash message area |
| `pagetitle` | *(kosong)* | Ya | Judul halaman (hidden di index) |
| `content` | *(kosong)* | **Ya — wajib** | Konten utama app |
| `footer` | `cubeFooter.html` | Jarang | Copyright |
| `customVueLoader` | httpVueLoader handler | Bisa | Custom component loader |
| `js` | Vue init + components | Hati-hati | Override = harus include semua default |
| `externalJS` | *(kosong)* | Ya | Script tambahan post-Vue |

---

## 10. CSS Class Reference

### Layout Classes

| Class | Element | Fungsi |
|-------|---------|--------|
| `.page-wrapper` | `#app` | Root wrapper, juga Vue mount point |
| `.page-wrapper.toggled` | — | Sidebar collapsed |
| `.page-wrapper.pinned` | — | Sidebar pinned (hover expand) |
| `.main-container` | — | Flex container sidebar + app |
| `.sidebar-wrapper` | `#sidebar` | Sidebar nav |
| `.app-container` | — | Area kanan (header+content+footer) |
| `.app-header` | — | Topbar header |
| `.app-body` | — | Content area |
| `.app-footer` | — | Footer |

### Header Classes

| Class | Fungsi |
|-------|--------|
| `.header-actions` | Wrapper kanan (instansi + user) |
| `.header-actions-container.rounded-4` | Container dengan rounded corner |
| `.header-actions-avatar` | Circle avatar (huruf pertama nama) |
| `.user-settings` | User dropdown trigger |
| `.app-brand-sm` | Logo mobile |

---

## File Terkait

| File | Keterangan |
|------|------------|
| `core/template/cube/cubeLayout.html` | Layout master + side panel + Vue init |
| `core/template/cube/cubeHead.html` | `<head>` resources |
| `core/template/cube/cubeHeader.html` | Topbar |
| `core/template/cube/cubeSideNav.html` | Sidebar menu default |
| `core/template/cube/cubeFooter.html` | Footer |
| `public/cube/js/custom.js` | Sidebar JS + BS5 init (tooltip, popover) |
| `public/cube/css/main.min.css` | Theme CSS |
| `apps/gov2option/vue/cube-instansi.vue` | Side panel instansi |
| `apps/gov2option/vue/cube-menu-settings.vue` | Side panel pengaturan |
| `apps/components/vue/gov2navbreadcrumb.vue` | Breadcrumb component |

## Lihat Juga

- [Options & Services](14-Options) — Offcanvas pengaturan
- [Pageroles](15-Pageroles) — Access control
- [Instansi / Unit Kerja](16-UnitKerja) — Side panel instansi detail

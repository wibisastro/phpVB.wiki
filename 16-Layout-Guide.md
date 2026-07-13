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

<img width="828" height="529" alt="Layout Overview" src="https://github.com/user-attachments/assets/2838d3cd-3897-4496-b41d-5698b00d7274" />

**Side Panel Offcanvas** — floating `offcanvas-end`, di dalam `#app`. Views: `instansi` (cube-instansi.vue) · `pengaturan` (cube-menu-settings.vue). Toggle via `openSidePanel(view)`.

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
| 4 | `dist/style.css?v=5.1.2` | phpVB core bundle CSS (Vue 3, v5.1.2) |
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
| 1 | `dist/main.js?v=5.1.2` | phpVB core bundle: Vue 3 + mitt eventBus + vue3-sfc-loader + komponen inti (lihat [Frontend Build](23-Frontend-Build)) |
| 2 | `axios.min.js` + baseURL config | HTTP client |
| 3 | `gov2form.js` | Form utilities |
| 4 | `iframeResizer.min.js` | Auto-resize iframe |
| 5 | Handsontable (CDN) | Spreadsheet |
| 6 | Chart.js 2.9.3 (CDN) | Charts |
| 7 | Lodash 4.17 (CDN) | Utility |
| 8 | `bootstrap.bundle.min.js` | BS5 JS |
| 9 | OverlayScrollbars (vanilla) | Custom scrollbar — build vanilla v1.13.0, tanpa jQuery |

> **v5.1.1 (#6118 3b):** Vue 2 CDN, `bootstrap-vue.min.js`, `httpVueLoader.js`, `vue-scrollto.js`, dan Sortable/Vue.Draggable CDN diganti satu bundle `dist/main.js`. Shim `window.httpVueLoader` tetap tersedia untuk registrasi `.vue` runtime.

> **v5.1.2 (#6118 3c):** jQuery dihapus total — `cube/js/custom.js` (sidebar) & `custom-scrollbar.js` ditulis ulang vanilla, OverlayScrollbars pindah ke build vanilla. Lihat [Release notes v5.1.2](v5.1.2).

### Axios Config

```js
axios.defaults.baseURL = "{protocol}://{SERVER_NAME}";
// Interceptor: relative URL di-prefix dengan "/"
```

### EventBus

```js
// disediakan bundle (dist/main.js) — mitt + alias API Vue 2
window.eventBus // .$on / .$emit / .$off / .$once
```

Sejak v5.1.1 eventBus = [mitt](https://github.com/developit/mitt) dengan alias `$on/$emit/$off/$once`, jadi kode lama `eventBus.$on(...)` tetap bekerja. Untuk komunikasi antar-komponen yang tidak parent-child.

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

| (1) Toggle | (2) Bell | (3) Home | (4) Breadcrumb | (5) Instansi | (6) User |
|:---:|:---:|:---:|:---|:---|:---|
| `≡` `⊞` | `🔔` ³ | `🏠` | Home / App / **Page** | `🏢` Kementerian XYZ | Nama User **[U]** ▾ |

**Mobile (<992px, logged in):**

| (1) Toggle | (2) Bell | (2a) Logo | (5) Instansi | (6) User |
|:---:|:---:|:---:|:---:|:---:|
| `≡` `⊞` | `🔔` ³ | **LOGO** | `🏢` | **[U]** ▾ |

**Guest (belum login):**

| (1) Toggle | (3) Home | (4) Breadcrumb | (6a) Auth |
|:---:|:---:|:---|:---|
| `≡` `⊞` | `🏠` | Home / **Page** | `[Signup]` **[Login]** |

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

Mekanisme: **pure DOM toggle** (`display:none`), bukan Vue reactivity. Ini sengaja karena `{% block js %}` override issue — lihat [Side Panel & Instansi](14-UnitKerja).

### Panel Views

| View | Trigger | Title | Vue Component |
|------|---------|-------|---------------|
| `instansi` | Klik topbar instansi / sidebar Instansi | `<i class="bi-building"> Instansi` | `cube-instansi.vue` |
| `pengaturan` | Klik "Pengaturan" di dropdown/sidebar | `<i class="bi-gear"> Pengaturan` | `cube-menu-settings.vue` |

---

## 7. Vue Instance & Component Registration

**Lokasi:** Bagian bawah `cubeLayout.html`

```js
window.__vueApp = phpvb.createPageApp({
  el: '#app',
  components: {
    'cube-menu-settings': httpVueLoader('.../cube-menu-settings.vue'),
    'cube-instansi': httpVueLoader('.../cube-instansi.vue'),
    'gov2navbreadcrumb': httpVueLoader('.../gov2navbreadcrumb.vue'),
    // + komponen dari app via $doc->component()
  },
});
```

Komponen **inti** (gov2table, gov2pagination, gov2notification, gov2search, gov2formfield, gov2button, dkk.) tidak diregistrasi di sini lagi — sejak v5.1.1 teregistrasi **global** dari bundle `dist/main.js` (lihat [Frontend Build](23-Frontend-Build)). `httpVueLoader(url)` = shim ke vue3-sfc-loader (async component).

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

### Custom Loader — `{% block customVueLoader %}`

**v5.1.1:** block ini sekarang **kosong** di layout — fallback path per-portal (coba `/<app-halaman>/vue/<file>` dulu, baru URL asli) sudah perilaku default adaptor vue3-sfc-loader di bundle. Block dipertahankan untuk kompat template turunan yang meng-override.

Perilaku lama (override `httpVueLoader.httpRequest`) dipakai untuk:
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
| 2 | `{% block customVueLoader %}` | custom loader (kosong sejak v5.1.1) |
| 3 | `phpvb.createPageApp({...})` | Mount aplikasi halaman (Vue 3) |
| 4 | `{% block externalJS %}` | Slot untuk JS tambahan per-app |
| 5 | `openSidePanel()` | Global function side panel |
| 6 | `cube/js/custom.js` | Sidebar toggle/pin + tooltip/popover init |
| 7 | iFrameResize guard | Auto-resize iframe jika ada `.saas-frame iframe` |

### `{% block js %}`

**Di dalam** `phpvb.createPageApp({...})`. App bisa override untuk tambah `data`, `methods`, `mounted`, dll — tapi **harus include** `el: '#app'` dan semua default components.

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
| `customVueLoader` | custom loader (kosong default) | Bisa | Custom component loader |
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

## 11. Markdown Renderer

Library `league/commonmark` (GFM) untuk render file `.md` ke HTML.

### Class

| Class | File | Fungsi |
|-------|------|--------|
| `Gov2lib\markdown` | `core/lib/markdown.php` | Static: `render($string)`, `renderFile($path)` |
| `Gov2lib\MarkdownExtension` | `core/lib/MarkdownExtension.php` | Twig filter `\|markdown` |

### Penggunaan Manual di Controller

```php
$doc->body("readmeHtml", \Gov2lib\markdown::renderFile(__DIR__ . '/README.md'));
```

### Shortcut: `body('readMD')` — Konvensi Folder `md/`

Convenience shortcut untuk pola umum: simpan konten markdown di folder `md/` sebelahan controller, lalu render lewat satu baris. Resolusi file otomatis dengan graceful fallback chain.

**Lokasi file:**

```
apps/gov2example/
├── index.php
├── model/index.php
└── md/
    ├── index.md         ← default untuk class index
    └── tentang.md       ← named, dipanggil eksplisit
```

**Pemanggilan:**

```php
$doc->body('readMD');             // → md/{class-short-name}.md (auto)
$doc->body('readMD', 'tentang');  // → md/tentang.md (eksplisit)
```

> `name` **tidak boleh mengandung titik** — titik di-reserve sebagai separator tenant prefix (lihat di bawah).

**Fallback chain saat file tidak ditemukan:**

1. `core/lib/md_missing.md` — template error (dengan `{path}` substitution)
2. Hardcoded HTML notice — final fallback kalau template hilang

### Multi-Tenant: Override Konten Per-Domain

Untuk app yang dipakai banyak tenant (multi-domain), konten markdown bisa di-override per-tenant via naming convention `{tenant}.{name}.md`.

**Resolusi tenant slug (urutan prioritas):**

1. **Atribut XML eksplisit** `tenant="..."` di `config.{stage}.xml`
2. **Auto-derive dari subdomain** — label pertama `SERVER_NAME` (lowercase)
3. **Kosong** → tidak ada lookup tenant-specific, langsung pakai generic

```xml
<domain>
    <!-- Eksplisit (override otomatis): -->
    <portal.bkpm.go.id tenant="bkpm">home</portal.bkpm.go.id>

    <!-- Auto-derive: tenant = "bkpm" -->
    <bkpm.gov2.web.id>home</bkpm.gov2.web.id>

    <!-- localhost / single-label hostname → tenant kosong -->
    <localhost>home</localhost>
</domain>
```

**Struktur folder `md/`:**

```
apps/home/md/
├── index.md             ← Generic (fallback semua tenant)
├── tentang.md
├── bkpm/                ← Namespace tenant "bkpm"
│   ├── index.md
│   ├── tentang.md
│   └── kontak.md
└── kemenko/
    ├── index.md
    └── tentang.md
```

**Resolution chain dengan tenant aktif (first match wins):**

1. `md/{tenant}/{name}.md` — tenant subfolder
2. `md/{name}.md` — generic fallback
3. `core/lib/md_missing.md` — error template

**Aturan & catatan:**

- Tenant slug di-sanitasi ke `^[a-z0-9_-]+$` — selain itu di-skip (hostname seperti `192.168.1.1` → tenant kosong)
- Pemanggilan dari controller **tidak berubah**: `$doc->body('readMD', 'tentang')` — tenant resolution otomatis
- Auto-derive subdomain cocok untuk skenario `{tenant}.domain-utama.tld`. Untuk struktur lain (misal `portal.bkpm.go.id` di mana `bkpm` ada di tengah) pakai atribut `tenant="..."` eksplisit
- Implementasi: [`document::resolveMD()`](https://github.com/wibisastro/phpVB/blob/master/core/lib/document.php) + [`document::resolveTenant()`](https://github.com/wibisastro/phpVB/blob/master/core/lib/document.php)

### Penggunaan di Twig Template

```twig
{{ readmeHtml|raw }}
{# atau langsung dari string: #}
{{ markdownString|markdown }}
```

Extension diregister otomatis di `core/init/template.php`.

---

## Lihat Juga

- [Options & Services](12-Options) — Offcanvas pengaturan
- [Pageroles](13-Pageroles) — Access control
- [Instansi / Unit Kerja](14-UnitKerja) — Side panel instansi detail

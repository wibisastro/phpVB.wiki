# Menu System Guide

Panduan lengkap sistem menu di phpVB — arsitektur, tiga mode rendering, dan pattern implementasi untuk program banyak aplikasi.

## Overview

Menu di phpVB di-manage oleh komponen `gov2nav` yang menyediakan:
- **Server-side rendering** (Twig) untuk menu statis atau per-app
- **Client-side rendering** (Vue.js) untuk menu dinamis dengan state persistence
- **Breadcrumb navigation** untuk struktur halaman
- **Sidebar collapse/pin** dengan localStorage persistence

Sidebar menu render di [16-Layout-Guide](16-Layout-Guide) block `{% block sidebar %}` dan support nested treeview dengan animasi smooth.

---

## Arsitektur: Tiga Mode Menu

Setiap app memilih **satu dari tiga mode** untuk menampilkan menu:

### Mode 1: Core Default Menu

```php
// Di controller
$self->take('components', 'gov2nav', 'setDefaultNav');
```

**Sumber:** `core/config/menu.{STAGE}.xml` (fallback core menu)

**Kapan pakai:** Program sederhana, satu master menu untuk seluruh aplikasi.

**Contoh struktur:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<mainmenu>
  <menu>
    <caption>Components</caption>
    <url>/components</url>
    <menu>
      <caption>Navigation</caption>
      <url>/components/gov2nav</url>
    </menu>
  </menu>
</mainmenu>
```

**Render:** Server-side Twig via `gov2navMenu.html` → `<ul class="sidebar-menu">` dengan highlight current page otomatis.

---

### Mode 2: App Override dengan XML File

```php
// Di controller
$self->take('components', 'gov2nav', 'setDefaultNav', 'menu.xml');
```

**Sumber:** `apps/{appID}/xml/menu.xml`

**Kapan pakai:** Setiap app punya menu sendiri (berbeda dari core), tapi menu-nya statis.

**Contoh:**
```php
// apps/gov2survey/index.php
function __construct() {
    parent::__construct();
    $self->takeAll("components");
}

function index() {
    $self->take('components', 'gov2nav', 'setDefaultNav', 'menu.xml');
    // ... rest of code
}
```

**File:** `apps/gov2survey/xml/menu.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<mainmenu>
  <menu>
    <caption>Kuesioner</caption>
    <url>/survey/kuesioner</url>
    <icon>fa fa-edit</icon>
  </menu>
  <menu>
    <caption>Survey</caption>
    <url>/survey/survey</url>
    <icon>fa fa-bullhorn</icon>
  </menu>
</mainmenu>
```

**Render:** Server-side Twig (sama seperti Mode 1) → sidebar-menu dengan highlight.

**Path resolution:**
- Param `'menu.xml'` → load dari `apps/{appID}/xml/menu.xml`
- Kalo file tidak ada → throw exception `NoNavXMLFile`
- Support `.dev.xml` dan `.local.xml` untuk environment berbeda

---

### Mode 3: Custom Vue Async Menu

```php
// Di controller
$self->gov2nav->setCustomNav();
```

**Render:** Vue.js component `<menu-custom>` yang fetch menu via AJAX setelah halaman render.

**Kapan pakai:** Menu perlu dynamic (filter by role, permission, agregat dari multiple apps), atau Anda mau interactive menu state (submenu open/close).

**Alur:**

1. **Controller register template Vue:**
   ```php
   function __construct() {
       $self->takeAll("components");
   }
   
   function index() {
       $self->gov2nav->setCustomNav();
       $self->content();
   }
   ```

2. **Template render `<menu-custom>` component:**
   ```html
   <!-- gov2navMenuCustom.html -->
   <menu-custom
     get-url="{{ pageID }}"
     root="{{ 'https://'~_SERVER['SERVER_NAME'] }}"
     profile="{{ profile }}"
   ></menu-custom>
   ```

3. **Vue component mount dan fetch:**
   ```js
   // menu-custom.vue:115-124
   mounted() {
       let url = '/'+this.getUrl+'/index/getMenus';
       axios.get(url)
           .then(response => this.loadMenu(response.data))
           .catch(error => this.loadMenuFail(error.response.data));
   }
   ```

4. **App expose `getMenus()` endpoint di index controller:**
   ```php
   // apps/gov2survey/index.php
   function getMenus() {
       global $self, $pageID;
       return $self->gov2nav->menubar($pageID, 'menu.xml');
   }
   ```

5. **Vue render hasil dengan interactive state:**
   - Submenu bisa di-expand/collapse dengan click
   - State submenu terbuka di-persist via `localStorage.pilih`
   - Auto-collapse di mobile (`<768px`)

**Keuntungan Mode 3:**
- Menu bisa dynamic (load dari DB, agregat dari apps lain)
- Interactive state persistence
- Event bus untuk komunikasi antar komponen

**Trade-off:**
- Ada 1x round-trip AJAX (axios), sehingga ada flash kosong sebelum menu muncul
- SEO-wise menu tidak ada di HTML awal (client-side rendered)

---

## Menu XML Format

Struktur `menu.xml` (untuk Mode 2 & 3):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mainmenu>
  <!-- Menu item tanpa submenu -->
  <menu>
    <caption>Dashboard</caption>
    <url>/myapp</url>
    <icon>fa fa-dashboard</icon>
  </menu>
  
  <!-- Menu parent dengan submenu (treeview) -->
  <menu>
    <caption>Data Management</caption>
    <url>/myapp/data</url>  <!-- URL parent (optional) -->
    <icon>fa fa-folder</icon>
    <menu>
      <caption>Users</caption>
      <url>/myapp/data/users</url>
      <icon>fa fa-users</icon>
    </menu>
    <menu>
      <caption>Roles</caption>
      <url>/myapp/data/roles</url>
      <icon>fa fa-lock</icon>
    </menu>
  </menu>
</mainmenu>
```

**Field:**
- `<caption>` (required) — label menu text
- `<url>` (required) — URL path, format `/appID` atau `/appID/method`
- `<icon>` (optional) — Bootstrap icon class (`fa fa-*` atau `bi bi-*`)
- `<menu>` nested — submenu items, unlimited nesting level

**Icon options:**
- Font Awesome 5: `fa fa-dashboard`, `fa fa-list`, `fa fa-edit`
- Bootstrap Icons: `bi bi-bar-chart-line`, `bi bi-gear`

**Highlight otomatis:** Current page di-highlight via `current-page` class berdasarkan URL match dengan controller path.

---

## Sidebar Rendering Behavior

### Dua Layer: Data vs Template

`setDefaultNav()` melakukan **dua hal** terpisah:

1. **Data accumulation** via `menubar()` — menu data dari XML diakumulasi ke `static $_menus`. Multi-call → multi-menu accumulated. Static method variable yang **persist antar instance** (basis class, bukan object).
2. **Template registration** via `sidebar()` + `content()` — register Twig template ke `$doc->sidebar` & `$doc->content` array. Idempotent: cek dulu apakah template sudah ter-register sebelum append.

```php
// gov2nav.php:setDefaultNav()
function setDefaultNav ($_menuFile="") {
    global $pageID, $config, $self, $doc;
    
    // 1. Data: boleh akumulasi (menubar pakai static $_menus)
    $this->menus = $this->menubar($pageID, $_menuFile);
    
    // 2. Template: hanya 1x — cek di $doc dengan substring match
    if (!$this->_alreadyRegistered($doc->sidebar ?? [], 'gov2navMenu.html')) {
        $this->sidebar('gov2navMenu.html');
    }
    if (!$this->_alreadyRegistered($doc->content ?? [], 'gov2navBreadcrumb.html')) {
        $this->content('gov2navBreadcrumb.html');
    }
    // ...
}

private function _alreadyRegistered($haystack, $needle) {
    foreach ((array)$haystack as $entry) {
        if (is_string($entry) && str_contains($entry, $needle)) {
            return true;
        }
    }
    return false;
}
```

**Kenapa cek di `$doc` bukan instance flag?**
[document.php:130](#) `take()` selalu bikin **new instance** setiap dipanggil:
```php
$this->{$class} = new $handler($dsn);
```
Jadi `$this->_sidebarRegistered` di instance pertama **hilang** saat instance kedua dibuat — instance flag tidak persist antar call. `$doc->sidebar` adalah array di document object yang **persist sepanjang request lifecycle** — sumber kebenaran sesungguhnya untuk template registration state.

**Kenapa pakai substring match (`str_contains`), bukan equality?**
Format penyimpanan di `$doc->sidebar` bisa bervariasi tergantung versi framework — kadang dengan prefix module (`@components/gov2navMenu.html`), kadang raw filename. Substring match lebih robust terhadap variasi ini.

**Template rendering:**
```twig
<!-- cubeBody.html:20-24 -->
{% block sidebar %}
    {% for item in sidebars %}
       {% include[item,'cubeMissingFile.html'] %}
    {% endfor %}
{% endblock %}
```

Template `gov2navMenu.html` iterate `menus`:
```twig
{% for mainmenu in menus %}    {# outer: setiap app #}
    {% for menu in mainmenu.menu %}    {# inner: items dalam app #}
```

### Konsekuensi: Multi-App Menu Composition Didukung

**Memang bisa panggil `setDefaultNav()` berkali-kali** — itu legitimate untuk menggabungkan menu dari beberapa app sibling:

```php
// ✅ BENAR — multi-app menu composition
function index() {
    // Menu app sendiri
    $self->gov2nav->setDefaultNav('menu.xml');
    
    // Menu dari app sibling (gov2option)
    $self->gov2nav->setDefaultNav('../gov2option/xml/menu.xml');
    
    $self->content();
}
```

**Hasilnya:**
- Data `menus` accumulate kedua menu set
- Template render 1x (sidebar + breadcrumb tidak duplikat)
- User lihat dua section menu di sidebar (label per app)

**Tetap valid juga (single app):**
```php
// ✅ BENAR — single app, panggil 1x di __construct
function __construct() {
    parent::__construct();
    $self->takeAll("components");
    $self->gov2nav->setDefaultNav('menu.xml');
}

function index() {
    $self->content();
}
```

### Bug History & Iterasi Fix

Multi-call setDefaultNav() ternyata punya beberapa lapis bug yang baru ketahuan setelah testing:

**Iterasi 1 — Bug awal (2x render = 4 elements)**
`setDefaultNav()` panggil `sidebar()` + `content()` tanpa guard. 2x call → template register 2x → render 4x (2 menu + 2 breadcrumb).

**Iterasi 2 — Salah fix: early-return guard**
Sempat dicoba pakai `static $called` atau `$this->_navRegistered` flag. **Salah** — guard total memblokir call kedua, termasuk `menubar()` yang harus tetap akumulasi data. Akibatnya menu app kedua hilang sama sekali.

**Iterasi 3 — Pisahkan data vs template, instance flag**
Pakai `$this->_sidebarRegistered` & `$this->_breadcrumbRegistered` untuk dedup template only. **Tidak bekerja** karena `take()` di document.php bikin instance baru tiap call → flag instance pertama hilang saat instance kedua dibuat.

**Iterasi 4 — Cek `$doc->sidebar` dengan exact match (`in_array`)**
Cek di `$doc` (persist sepanjang request) bukan instance. **Bekerja sebagian** — tapi gagal kalau format penyimpanan di server beda dari ekspektasi (mis. tanpa prefix `@components/`).

**Iterasi 5 — Substring match (final)**
Pakai `str_contains` untuk match nama file regardless of prefix. Tahan terhadap variasi framework version. Final solution.

**Pelajaran:**
- Jangan lewatkan testing dengan deploy sebenarnya — bug instance-flag baru ketahuan saat live test
- Selalu cek root cause: `take()` bikin instance baru adalah temuan kritis yang awalnya tidak terlihat dari permukaan

---

## Multi-App Architecture: Menu Aggregation

Kalo program punya **banyak aplikasi** (gov2survey, gov2option, gov2pipe) dan Anda mau **satu menu untuk seluruh program**, ada beberapa pattern:

### Pattern 1: Core Menu (Simple)

**Master menu di core, semua app pakai:**

```xml
<!-- core/config/menu.dev.xml -->
<mainmenu>
  <menu>
    <caption>Survey</caption>
    <url>/gov2survey</url>
  </menu>
  <menu>
    <caption>Options</caption>
    <url>/gov2option</url>
  </menu>
  <menu>
    <caption>Pipa</caption>
    <url>/gov2pipe</url>
  </menu>
</mainmenu>
```

**Semua app:**
```php
// apps/gov2survey/index.php, apps/gov2option/index.php, etc.
function __construct() {
    $self->takeAll("components");
}

function index() {
    $self->take('components', 'gov2nav', 'setDefaultNav');  // pakai core
}
```

**Keuntungan:** Simple, maintainable dari satu tempat
**Kekurangan:** Menu statis, tidak bisa conditional (hide/show by role)

---

### Pattern 2: Main App Aggregates (Dynamic)

**Satu "main app" (misal gov2option) aggregate menu dari apps lain:**

```php
// apps/gov2option/index.php
function __construct() {
    parent::__construct();
    $self->takeAll("components");
}

function index() {
    $self->gov2nav->setCustomNav();
}

function getMenus() {
    global $self, $pageID;
    
    // Menu gov2option sendiri
    $menus = $self->gov2nav->menubar($pageID, 'menu.xml');
    
    // Aggregate menu dari apps lain
    $surveyMenu = $this->loadMenuFromApp('gov2survey');
    $pipeMenu = $this->loadMenuFromApp('gov2pipe');
    
    // Merge ke menu utama
    if (isset($menus[0]['menu']) && is_array($menus[0]['menu'])) {
        $menus[0]['menu'] = array_merge(
            $menus[0]['menu'],
            $surveyMenu,
            $pipeMenu
        );
    }
    
    return $menus;
}

private function loadMenuFromApp($appID) {
    $xmlPath = __DIR__."/../{$appID}/xml/menu.xml";
    if (file_exists($xmlPath)) {
        $xml = simplexml_load_file($xmlPath);
        return json_decode(json_encode($xml), TRUE)['menu'] ?? [];
    }
    return [];
}
```

**Setiap app lain (gov2survey, gov2pipe):**
```php
// apps/gov2survey/index.php, apps/gov2pipe/index.php
function index() {
    $self->take('components', 'gov2nav', 'setDefaultNav', 'menu.xml');
}
```

**Keuntungan:** Menu bisa dynamic, centralized di main app, setiap app tetap independen
**Kekurangan:** Coupling sedikit, main app harus tahu apps lain mana ada

---

### Pattern 3: Multi-Call Composition (Recommended)

**Pattern paling natural** — setiap app punya `menu.xml` sendiri, dan controller yang aktif memanggil `setDefaultNav()` **berkali-kali** untuk mengakumulasi menu dari beberapa app.

Ini didukung secara native karena:
- `menubar()` punya static `$_menus` yang akumulasi data per call
- `setDefaultNav()` guard registrasi template (hanya 1x), jadi tidak duplikat render

```php
// apps/gov2survey/index.php
function __construct() {
    parent::__construct();
    $self->takeAll("components");
}

function index() {
    global $self;
    
    // Menu app sendiri
    $self->gov2nav->setDefaultNav('menu.xml');
    
    // Tambahkan menu dari app sibling
    $self->gov2nav->setDefaultNav('../gov2option/xml/menu.xml');
    
    $self->content();
}
```

**Setiap app punya menu.xml sendiri:**
```
apps/
├── gov2survey/xml/menu.xml      ← Survey, Kuesioner, etc.
├── gov2option/xml/menu.xml      ← Settings, Configuration, etc.
└── gov2pipe/xml/menu.xml        ← Pipe management
```

**Hasil di sidebar:**
```
[Survey App Section]
  - Kuesioner
  - Survey
  - Survey Result

[Option App Section]
  - Settings
  - Configuration
```

**Keuntungan:**
- Setiap app tetap independent (punya menu.xml sendiri)
- Controller aktif decide menu mana yang muncul
- Tidak butuh "main aggregator app"
- Native support oleh framework

**Kekurangan:**
- Path relatif ke file XML app sibling perlu hati-hati
- Akses ke menu app lain perlu validasi (security: jangan expose menu yang seharusnya hidden)

---

**Rekomendasi:**
- **Pattern 3 (multi-call)** — default choice, paling alami untuk multi-app
- **Pattern 1 (core menu)** — kalo menu master sangat statis, sama untuk semua app
- **Pattern 2 (aggregator)** — kalo perlu dynamic logic (filter by role, dari DB, etc.)

---

## Submenu / Treeview

Sidebar support nested menu dengan slide animation:

```xml
<menu>
  <caption>Parent Menu</caption>
  <url>/parent</url>
  <icon>fa fa-folder</icon>
  <menu>
    <caption>Child 1</caption>
    <url>/parent/child1</url>
  </menu>
  <menu>
    <caption>Child 2</caption>
    <url>/parent/child2</url>
  </menu>
</menu>
```

**Render (Mode 1 & 2):**
```html
<!-- gov2navMenu.html -->
<li class="treeview">
  <a href="#!">
    <i class="bi bi-folder"></i>
    <span class="menu-text">Parent Menu</span>
  </a>
  <ul class="treeview-menu">
    <li><a href="/parent/child1">Child 1</a></li>
    <li><a href="/parent/child2">Child 2</a></li>
  </ul>
</li>
```

**Features:**
- Slide animation (300ms) via custom.js
- Highlight `active` class on parent jika child current
- State persistence via `localStorage('openSubmenu')`

---

## Sidebar Toggle & Pin

Dikelola oleh `cube/js/custom.js`:

| Tombol | Class | Fungsi | State Storage |
|--------|-------|--------|---------------|
| Hamburger (☰) | `.toggle-sidebar` | Toggle `.page-wrapper.toggled` — collapse sidebar | `localStorage('sidebarToggled')` |
| Pin (📌) | `.pin-sidebar` | Toggle `.page-wrapper.pinned` — sidebar tetap terbuka saat hover | `localStorage('sidebarPinned')` |

**CSS classes:**
```css
.page-wrapper.toggled { /* sidebar collapsed */ }
.page-wrapper.pinned { /* sidebar pinned */ }
```

**Responsive:**
- Desktop (≥768px): Sidebar visible, bisa toggle/pin
- Mobile (<768px): Sidebar hidden, muncul overlay saat toggle, pin button disabled

---

## Breadcrumb Navigation

Breadcrumb auto-generated dari menu XML structure, menunjukkan path ke halaman current.

**Render:**
```twig
{# cubeLayout.html #}
{% include('@components/gov2navBreadcrumb.html') %}
```

**Setup di controller:**
```php
// gov2nav.php:setDefaultNav()
$this->content('gov2navBreadcrumb.html');
```

**Custom breadcrumb (override):**
```php
$doc->body("breadcrumb", [
    ['url' => '/myapp', 'text' => 'Home'],
    ['url' => '/myapp/items', 'text' => 'Items'],
    ['url' => '', 'text' => 'Detail']  // current page (empty URL)
]);
```

---

## Implementation Checklist

Untuk setup menu di app baru:

- [ ] **Pilih mode:** Default (core), override (menu.xml), atau custom (Vue)
- [ ] **Create menu file** (kalo mode 2/3):
  - Path: `apps/{appID}/xml/menu.xml`
  - Format: XML dengan `<mainmenu>` root
- [ ] **Call method di controller:**
  ```php
  // Mode 1
  $self->take('components', 'gov2nav', 'setDefaultNav');
  
  // Mode 2
  $self->take('components', 'gov2nav', 'setDefaultNav', 'menu.xml');
  
  // Mode 3
  $self->gov2nav->setCustomNav();
  ```
- [ ] **Implement `getMenus()` endpoint** (kalo mode 3):
  ```php
  function getMenus() {
      global $self, $pageID;
      return $self->gov2nav->menubar($pageID, 'menu.xml');
  }
  ```
- [ ] **Test menu rendering** — sidebar muncul, highlight benar, submenu expand
- [ ] **Test responsive** — sidebar collapse di mobile
- [ ] **Test breadcrumb** — path trace dari root ke current page

---

## Sub-page (Level-3) Menu Support

Untuk pola "tumpangkan ke controller induk" — satu controller (mis. `sambung`) handle beberapa method URL (`/sambung`, `/sambung/webdav`, `/sambung/sftp`, `/sambung/gdrive`) — sidebar dan breadcrumb support level-3 nesting.

### Menu XML Pattern

```xml
<menu>
  <caption>Penyambungan</caption>
  <url>/ingest/sambung</url>
  <menu>
    <caption>DAV</caption>
    <url>/ingest/sambung/webdav</url>
  </menu>
  <menu>
    <caption>SFTP</caption>
    <url>/ingest/sambung/sftp</url>
  </menu>
  <menu>
    <caption>GDrive</caption>
    <url>/ingest/sambung/gdrive</url>
  </menu>
</menu>
```

Pattern URL `/{pageID}/{className}/{cmdID}` — `cmdID` di-parse dari segmen URL ke-4 oleh `route.php` dan tersedia sebagai Twig var.

### Sidebar Behavior

- Item parent dengan `<menu>` children dirender sebagai `<li class="treeview">` dengan caret icon
- Submenu collapse default; auto-expand kalau salah satu child URL match `/pageID/className/cmdID`
- Click parent dengan `href` asli (bukan `#!`) — tetap navigate ke parent index sambil toggle submenu
- Click sub-item — navigate ke URL level-3

```html
<!-- gov2navMenu.html render -->
<li class="treeview active">
  <a href="/ingest/sambung" class="active-sub">
    Penyambungan
    <i class="bi bi-caret-right-fill"></i>
  </a>
  <ul class="treeview-menu">
    <li class="current-page"><a href="/ingest/sambung/webdav" class="active-sub">DAV</a></li>
    <li><a href="/ingest/sambung/sftp">SFTP</a></li>
    <li><a href="/ingest/sambung/gdrive">GDrive</a></li>
  </ul>
</li>
```

### Breadcrumb Behavior

Endpoint `/components/gov2nav/breadcrumb/{pageID}/{className}[/{xml}]?cmdID={cmdID}`:

**Walker (depth-first, deepest-match-wins):**
- Selalu recurse ke children — parent dengan URL sama dengan child (mis. SAKIP=`/aisakip/wajib` + Dokumen Wajib=`/aisakip/wajib`) tidak block leaf-level match. Hasil: `Home > SAKIP > Dokumen Wajib`, bukan cuma `Home > SAKIP`.
- Path order root → leaf via `$_ancestors` parameter — semua ancestor ke-bubble (bukan cuma 1 level di atas leaf). Untuk `/ingest/sambung/webdav`: `Home > Dokumen > Penyambungan > DAV`.
- Coba match URL level-3 dulu kalau cmdID di-set (`/pageID/className/cmdID`); fallback ke level-2 (`/pageID/className`) bila tidak ketemu.

**Fallback untuk app index page:**

Kalau walker return empty (mis. `/aisakip` atau `/ingest` — tidak ada URL exact-match di menu), endpoint pakai **first top-level menu item** sebagai breadcrumb. Hasil: `/aisakip` → `Home > SAKIP`, `/ingest` → `Home > Dokumen`.

**Pathurl resolution di `setDefaultNav()`:**

`pathurl` Vue var di-set saat menu yang di-load **"milik" app aktif**. Guard via `_menuContainsActiveUrl()` recursive cek pattern (urutan dari spesifik ke umum):

1. `/pageID/className/cmdID` — level-3 leaf exact
2. `/pageID/className` — level-2 exact
3. `/pageID` — homepage saat className=index
4. `/pageID/...` — prefix match (menu berisi entry untuk app ini, cukup untuk anggap "owner")

Pattern ke-4 (prefix) penting untuk app index page yang tidak punya URL exact: `/aisakip` tidak ada di aisakip menu, tapi menu berisi `/aisakip/wajib`, `/aisakip/audit`, dll → guard pass → pathurl set ke aisakip menu → endpoint load aisakip menu → fallback top-level "SAKIP".

```php
// Saat sambung/webdav controller call setDefaultNav 3x:
//   call 1 (../../aisakip/xml/dashboard.xml) → guard reject (URL /aisakip/* tidak prefix /ingest/)
//   call 2 (menu.xml = ingest's)             → guard PASS (URL /ingest/sambung match exact level-2)
//   call 3 (../../aisakip/xml/menu.xml)      → guard reject (URL /aisakip/* tidak prefix /ingest/)
```

Constructor `gov2nav` set default pathurl HANYA kalau belum ada (`!isset($GLOBALS['vueData']['pathurl'])`) — mencegah multi-take instantiation me-reset pathurl yang sudah benar dari setDefaultNav sebelumnya.

### Cube custom.js: Parent Link Navigation

`public/cube/js/custom.js` di-update agar `e.preventDefault()` hanya fire untuk href placeholder (`#!`, `#`, kosong). Link dengan href asli (mis. `/ingest/sambung`) tetap navigate sambil toggle submenu — sehingga parent menu tetap accessible sebagai destination, bukan cuma toggle.

---

## Recent Changes

**v2.1:** Renamed `setDefaultNavCustom()` → `setCustomNav()` untuk naming clarity (custom vs default, tidak mixed).

**v2.2:** Multi-call menu composition support. `setDefaultNav()` sekarang idempotent untuk template registration tapi tetap akumulasi data via `menubar()` — boleh dipanggil berkali-kali untuk menggabungkan menu dari multiple sibling app. Fix pakai substring match di `$doc->sidebar`/`$doc->content` agar robust terhadap variasi format penyimpanan dan multi-instance dari `take()`.

**v2.3 (10 Mei 2026):** Sub-page level-3 menu support + breadcrumb fix.
- `gov2navMenu.html`: render submenu level-3 dengan treeview collapse pattern (auto-expand kalau anak aktif).
- `cubeHeader.html`: `<gov2navbreadcrumb :path-url="pathurl">` (Vue dynamic binding) menggantikan hardcoded path-url tanpa xml segment — dulu breadcrumb miss di app multi-menu.
- `model/gov2nav.php`:
  - Constructor guard `!isset($GLOBALS['vueData']['pathurl'])` — multi-take tidak reset pathurl yang sudah benar.
  - `setDefaultNav` guard `_menuContainsActiveUrl()` recursive — pathurl hanya di-set kalau menu file berisi URL halaman aktif (level-2 atau level-3).
  - Walker `breadcrumb()` terima param `$_cmdID` untuk match URL level-3.
- `apps/components/gov2nav.php` endpoint `breadcrumb()` baca `$_GET['cmdID']`, coba level-3 dulu fallback level-2.
- `cube/js/custom.js`: parent treeview dengan href asli tetap bisa diklik untuk navigate (preventDefault hanya untuk `#!`/`#`/kosong).

**v2.4 (10 Mei 2026):** Breadcrumb walker rewrite + index page support.
- **Walker depth-first deepest-match-wins** (`model/gov2nav.php`): selalu recurse ke children (bukan if-elseif), ancestors di-pass via parameter, replace `$this->breadcrumb` saat match. Hasil: parent+child URL sama → leaf wins (`/aisakip/wajib` jadi `SAKIP > Dokumen Wajib`); semua ancestor ke-bubble (`/ingest/sambung/webdav` jadi `Dokumen > Penyambungan > DAV`, bukan cuma `Penyambungan > DAV`).
- **Endpoint fallback ke top-level menu item** (`apps/components/gov2nav.php`): walker empty → ambil first top-level item caption. Mengatasi app index URLs (`/aisakip`, `/ingest`) yang tidak punya URL exact di menu.
- **Guard prefix `/pageID/`** (`_menuContainsActiveUrl`): tambah pattern URL prefix selain exact-match. Menu yang berisi entry untuk app aktif (mis. aisakip menu punya `/aisakip/wajib`) dianggap "owner" → guard pass untuk app index page yang tidak punya URL exact. Multi-call SAKIPAI tetap selektif: `/aisakip/*` URLs tidak prefix `/ingest/` → reject untuk pageID=ingest.
- **Krsort dihilangkan di endpoint** — walker baru output ordered array root-to-leaf, no reverse needed.

---

## Troubleshooting

### Menu duplikat / muncul berkali-kali

**Gejala:** Sidebar render menu items duplikat atau menu file's content muncul beberapa kali.

**Diagnosis:**
1. View source halaman di browser, hitung berapa banyak `<ul class="sidebar-menu">`:
   - 1 ul = template tidak duplikat (data accumulation dari multi-call wajar)
   - 2+ ul = template duplikat = bug atau code lama belum di-deploy
2. Hitung berapa banyak top-level `<li>` di dalam ul. Bandingkan dengan jumlah yang diharapkan dari menu.xml files.

**Penyebab umum:**
- **Code lama di server** — push ke git tapi server belum `git pull`. Cek `mtime` file `gov2nav.php` di sandbox vs commit terbaru.
- **OPcache hold bytecode lama** — file di server sudah update tapi PHP serve dari cache. Solusi: `sudo systemctl reload php-fpm` atau `php -r "opcache_reset();"`.
- **Stale menu.xml di server** — agent atau pengguna sebelumnya pernah merge menu ke satu file (mis. Dokumen sisip di antara Dashboard dan SAKIP), commit revert ada di local tapi belum sampai server.

**Cara verifikasi server vs local:**
```bash
# Di server
cat /var/dev/sandbox/apps/{app}/xml/menu.xml
git -C /var/dev/sandbox/apps/{app} log --oneline -3

# Bandingkan dengan local
git log --oneline -3
```

Kalau commit terakhir di server beda dari local, server perlu `git pull` lalu reload opcache.

### Menu app sibling tidak muncul

**Gejala:** Memanggil `setDefaultNav('../sibling/xml/menu.xml')` tapi menu sibling tidak muncul.

**Diagnosis:**
1. Cek path resolution: `apps/components/model/../../{pageID}/xml/{menuFile}` — pastikan resolve ke file yang ada
2. Cek file permissions
3. Cek log error untuk exception `NoNavXMLFile`

**Solusi:** Gunakan path relatif yang benar dari `$pageID`. Contoh dari /aisakip URL:
```php
$self->take('components','gov2nav','setDefaultNav','../../ingest/xml/menu.xml');
```
Path resolve: `apps/components/model/../../aisakip/xml/../../ingest/xml/menu.xml` → `apps/ingest/xml/menu.xml` ✓

### Breadcrumb tidak muncul di app multi-menu

**Gejala:** Halaman level-2/level-3 (mis. `/ingest/sambung/webdav`) — sidebar muncul tapi breadcrumb header kosong.

**Diagnosis:**
1. Curl breadcrumb endpoint dengan Accept JSON:
   ```bash
   curl -s -H "Accept: application/json" \
     "https://{domain}/components/gov2nav/breadcrumb/{pageID}/{className}/{xml}?cmdID={cmdID}"
   ```
   Kalau return cuma `[{"caption":"Home",...}]` (1 entry), Vue v-if `pathData.length > 1` false → tidak render.
2. View source halaman, cari `pathurl":"...` di vueData JSON. Kalau formatnya `/components/gov2nav/breadcrumb/{pageID}/{className}?cmdID={cmdID}` (TANPA xml segment), berarti pathurl stuck di constructor default — guard `setDefaultNav` reject SEMUA call atau constructor overwrite hasil setDefaultNav yang benar.

**Penyebab umum:**
- **Multi-take overwrite (pre-v2.3 bug):** Setiap `take('components','gov2nav','setDefaultNav', ...)` instantiate gov2nav baru → constructor jalan lagi & reset `$GLOBALS['vueData']['pathurl']` ke default. Sequence sambung/webdav: call 2 set pathurl benar, call 3 constructor reset, guard call 3 reject → pathurl stuck di default. **Fix v2.3:** constructor guard `!isset(...)`.
- **Menu file tidak berisi URL halaman aktif** — guard `_menuContainsActiveUrl()` reject semua menu file yang di-load. Pastikan minimal satu `setDefaultNav('namafile.xml')` me-load menu yang punya entry `/pageID/className` atau `/pageID/className/cmdID`.

**Cara verifikasi cepat:**
```bash
# Kalau pakai curl tanpa Accept, framework respond HTML page (auth-aware).
# Wajib pakai header Accept: application/json untuk lihat raw breadcrumb data.
curl -s -H "Accept: application/json" "$URL"
```

### Order menu tidak sesuai harapan

**Gejala:** Menu order di sidebar tidak match urutan call `setDefaultNav`.

**Penyebab umum:**
- **Server di state lama dengan menu.xml merged** — kalau dulu pernah unified, server mungkin masih di commit revert. Pull latest.
- **PHP-FPM static `$_menus` persist** — sangat jarang, biasanya reset per request. Restart php-fpm untuk pastikan.

Catatan: Order rendering = order call `setDefaultNav`. Setiap call append ke `$_menus`, template iterate sequentially.

---

## Related Documentation

- [16. Layout Guide](16-Layout-Guide) — Twig block structure, sidebar area, responsive behavior
- [08. Components](08-Components) — gov2nav component detail, gov2notification, other components
- [13. Pageroles](13-Pageroles) — Access control untuk menu items (role-based visibility)

---

## Contoh Lengkap

**File tree:**
```
apps/myapp/
├── index.php
├── xml/
│   └── menu.xml
└── view/
    └── index.html
```

**apps/myapp/xml/menu.xml:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<mainmenu>
  <menu>
    <caption>Dashboard</caption>
    <url>/myapp</url>
    <icon>fa fa-dashboard</icon>
  </menu>
  <menu>
    <caption>Data</caption>
    <url>/myapp/data</url>
    <icon>fa fa-database</icon>
    <menu>
      <caption>Users</caption>
      <url>/myapp/data/users</url>
      <icon>fa fa-users</icon>
    </menu>
    <menu>
      <caption>Reports</caption>
      <url>/myapp/data/reports</url>
      <icon>fa fa-chart-bar</icon>
    </menu>
  </menu>
  <menu>
    <caption>Settings</caption>
    <url>/myapp/settings</url>
    <icon>fa fa-cog</icon>
  </menu>
</mainmenu>
```

**apps/myapp/index.php:**
```php
<?php namespace App\myapp;

class index extends \Gov2lib\api {
    function __construct() {
        global $self;
        parent::__construct();
        $self->takeAll("components");
        // Menu load once here
        $self->take('components', 'gov2nav', 'setDefaultNav', 'menu.xml');
    }
    
    function index() {
        global $doc;
        $doc->body("pageTitle", "Dashboard");
        $self->content();
    }
    
    function data() {
        global $doc;
        $doc->body("pageTitle", "Data Management");
        $self->content('data.html');
    }
    
    function settings() {
        global $doc;
        $doc->body("pageTitle", "Settings");
        $self->content('settings.html');
    }
}
```

**Result:** Sidebar menu dengan highlight otomatis sesuai current page, treeview expand/collapse smooth, responsive di mobile.

---

## FAQ

**Q: Bisa hide menu item by role?**
A: Tidak via menu.xml. Gunakan [13. Pageroles](13-Pageroles) untuk access control per halaman, atau implementasikan logic di `getMenus()` (Mode 3) untuk filter menu by role.

**Q: Bisa customize icon?**
A: Ya, gunakan Font Awesome (`fa fa-*`) atau Bootstrap Icons (`bi bi-*`) class di `<icon>` field.

**Q: Menu tidak muncul, cuma sidebar kosong?**
A: Check:
1. File `menu.xml` exist dan valid XML
2. Method call benar (`setDefaultNav()` dengan/tanpa param, atau `setCustomNav()`)
3. Kalo Mode 3, check browser console — AJAX error?
4. Check layout extend dari `cubeBody.html` yang punya `{% block sidebar %}`

**Q: Breadcrumb tidak match menu?**
A: Breadcrumb auto-generated dari menu structure. Pastikan URL di menu.xml match controller routing.

**Q: Multiple menus untuk berbeda user?**
A: Filter di `getMenus()` (Mode 3) berdasarkan `$self->ses->val['account_id']` atau role.

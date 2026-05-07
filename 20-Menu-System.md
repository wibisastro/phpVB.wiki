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

### Accumulation / Array Append

Setiap call `sidebar()` method **append ke array**, bukan replace:

```php
// document.php:198-215
public function sidebar(string $sidebarFile): void {
    global $doc;
    $doc->counter();
    $doc->sidebar[$doc->counter] = $sidebarFile;  // ← append
}
```

**Template rendering:**
```twig
<!-- cubeBody.html:20-24 -->
{% block sidebar %}
    {% for item in sidebars %}
       {% include[item,'cubeMissingFile.html'] %}
    {% endfor %}
{% endblock %}
```

Semua item di-include satu per satu.

### Konsekuensi

**Jangan panggil menu method berkali-kali dalam satu flow:**
```php
// ❌ JANGAN — menu akan render 2x
function index() {
    $self->gov2nav->setDefaultNav();
    $self->gov2nav->setDefaultNav();  // redundant
}
```

**Solusi:** Call **sekali saja** di `__construct()` atau di method utama:
```php
// ✅ BENAR
function __construct() {
    $self->takeAll("components");
    $self->gov2nav->setDefaultNav('menu.xml');  // cukup 1x
}

function index() {
    $self->content();
}

function detail() {
    $self->content('detail.html');
}
```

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

### Pattern 3: Sidebar Multiple Calls (Complex)

Jarang dipakai — hanya kalo ada "orchestrator controller" yang load resources dari multiple apps:

```php
// Ga praktis karena router hanya load 1 app per request
```

**Rekomendasi:** Pakai **Pattern 1** untuk program sederhana, **Pattern 2** kalo perlu dynamic.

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

## Recent Changes

**v2.1:** Renamed `setDefaultNavCustom()` → `setCustomNav()` untuk naming clarity (custom vs default, tidak mixed).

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

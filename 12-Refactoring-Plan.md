# Rencana Refactoring phpVB

**Tanggal:** 28 Februari 2026 (direvisi 4 Maret 2026)
**Target:** PHP 8.4 + Twig (dipertahankan) + Vue 3 (upgrade) + MySQL 8+ + Bootstrap 5 + PWA Ringan
**Arsitektur:** Hybrid Rendering — Twig merender layout server-side, Vue merender konten interaktif client-side

---

## Prinsip Refactoring

1. **Incremental** -- Refactor bertahap, setiap fase menghasilkan aplikasi yang tetap berjalan
2. **Backward Compatible** -- Fase awal tetap support pattern lama sambil introduce pattern baru
3. **Test-Driven** -- Setiap fase dimulai dengan menulis test, diakhiri dengan verifikasi
4. **Feature Parity** -- Tidak menambah fitur baru, fokus pada modernisasi
5. **Hybrid Rendering Dipertahankan** -- Twig tetap menjadi layout engine server-side, Vue tetap menjadi content renderer client-side. Tidak migrasi ke SPA murni.
6. **Kemudahan Pengembangan** -- Setiap keputusan arsitektur diukur dari: apakah developer daerah dengan keahlian PHP+HTML bisa memahami dan mengembangkannya?

---

## Fase 1: Foundation -- PHP 8.4 & Tooling (Minggu 1-2) ✅ COMPLETED (v5.0.1)

### 1.1 Upgrade PHP Runtime

**Target:** PHP 8.1 -> PHP 8.4

Langkah:
- Update `composer.json` platform config ke `"php": "8.4"`
- Jalankan `composer update` untuk memastikan semua dependency compatible
- Update Guzzle dari `~6.0` ke `^7.8` (breaking changes di HTTP client)
- Update MeekroDB ke `^2.5` (sudah compatible hingga PHP 8.5)
- Periksa deprecation notices dengan `phpcompatibility/php-compatibility`

### 1.2 Introduce Modern PHP Patterns

**File yang perlu diubah:** Seluruh `core/lib/*.php` (32 files) dan `apps/*/model/*.php`

Perubahan bertahap:

```php
// SEBELUM
function doBrowseTags ($source_id,...) {
    global $scriptID;
    ...
}

// SESUDAH (PHP 8.4)
public function doBrowseTags(int $source_id, mixed ...$args): array
{
    // $scriptID di-inject via constructor, bukan global
    ...
}
```

Checklist:
- [ ] Tambahkan visibility modifier (public/private/protected) ke semua method (partial -- class baru sudah, legacy belum)
- [ ] Tambahkan parameter type hints ke semua function (partial)
- [ ] Tambahkan return type declarations (partial)
- [ ] Ganti `gettype()` checks dengan union types dan `instanceof`
- [ ] Hapus semua `global $var` -- ganti dengan dependency injection (partial -- DI ready, legacy masih pakai global)
- [ ] Hapus variable variables (`${"_".$var}`) -- ganti dengan array/object
- [ ] Ganti `array()` syntax ke `[]` short syntax
- [ ] Terapkan `readonly` properties untuk immutable data (PHP 8.2+)
- [ ] Gunakan `match` expression sebagai pengganti switch (PHP 8.0+)
- [ ] Gunakan named arguments di tempat yang meningkatkan readability
- [x] Terapkan Enums untuk mengganti string constants (role, status, level) → **Done: UserRole, UserStatus, HttpMethod, NotificationType**

### 1.3 Setup Testing Framework

```bash
composer require --dev phpunit/phpunit ^11.0
composer require --dev mockery/mockery ^1.6
```

- Buat `phpunit.xml` configuration
- Buat `tests/` directory structure:
  ```
  tests/
  ├── Unit/
  │   ├── Lib/           # Test core library classes
  │   └── App/           # Test app model classes
  ├── Integration/       # Test database operations
  └── bootstrap.php      # Test autoloader
  ```
- Tulis test untuk class-class kritis: `gov2session`, `crudModel`, `dsnSource`

### 1.4 Setup Code Quality Tools

```bash
composer require --dev phpstan/phpstan ^2.0
composer require --dev friendsofphp/php-cs-fixer ^3.0
```

- Konfigurasi PHPStan level 5 (bertahap naik ke level 8)
- Konfigurasi PHP CS Fixer dengan ruleset PSR-12
- Tambahkan ke `composer.json` scripts:
  ```json
  "scripts": {
      "test": "phpunit",
      "lint": "phpstan analyse core/lib apps --level=5",
      "fix": "php-cs-fixer fix core/lib apps"
  }
  ```

**Deliverable Fase 1:** ✅ Codebase berjalan di PHP 8.4, dependency terupdate (Guzzle 7.8, FastRoute 1.3, phpdotenv 5.6), Enums ditambahkan (UserRole, UserStatus, HttpMethod, NotificationType), typed exceptions, helper functions, testing framework (PHPUnit 11, PHPStan 2, PHP-CS-Fixer 3) siap. **Dirilis sebagai v5.0.1.**

---

## Fase 2: Perbaikan Arsitektur (Minggu 3-5) ✅ COMPLETED (v5.0.2)

### 2.1 Dependency Injection Container

Hilangkan tight coupling via inheritance chain. Introduce DI container sederhana:

```php
// SEBELUM: Deep inheritance
// customException -> document -> dsnSource -> checkExist -> crudModel -> crudHandler

// SESUDAH: Composition over inheritance
namespace Gov2lib;

class Container
{
    private array $bindings = [];
    private array $instances = [];

    public function bind(string $abstract, callable $factory): void { ... }
    public function singleton(string $abstract, callable $factory): void { ... }
    public function make(string $abstract): mixed { ... }
}
```

Registrasi services:

```php
$container->singleton(DatabaseInterface::class, fn() => new SupabaseAdapter($config));
$container->singleton(SessionInterface::class, fn() => new JwtSession($config));
$container->singleton(TemplateInterface::class, fn() => new TwigRenderer($config));
```

### 2.2 Interface-Based Architecture

Buat interface contracts untuk setiap layer:

```
core/lib/
├── Contracts/
│   ├── DatabaseInterface.php      # query, insert, update, delete
│   ├── SessionInterface.php       # read, save, destroy, authenticate
│   ├── TemplateInterface.php      # render, body, error
│   ├── RouterInterface.php        # dispatch, addRoute
│   ├── CrudRepositoryInterface.php # doAdd, doUpdate, doDel, doRead, doBrowse
│   └── ConfigInterface.php        # get, has
├── Database/
│   ├── MeekroAdapter.php          # Implementasi MeekroDB (backward compat)
│   ├── SupabaseAdapter.php        # Implementasi Supabase (fase 4)
│   └── DatabaseManager.php        # Connection pooling & switching
├── Session/
│   ├── JwtSession.php             # Refactored dari gov2session
│   └── SupabaseAuthSession.php    # Supabase Auth (fase 4)
├── Http/
│   ├── Request.php                # Encapsulate $_GET, $_POST, $_SERVER
│   ├── Response.php               # JSON & HTML response
│   └── Middleware/                 # Auth, CORS, rate limiting
└── Config/
    ├── XmlConfig.php              # Load XML config (backward compat)
    └── EnvConfig.php              # Load .env config
```

### 2.3 Refactor Routing

Pisahkan routing dari business logic:

```php
// SEBELUM: route.php memuat handler langsung
// Semua logic di satu file panjang

// SESUDAH: Clean router
namespace Gov2lib\Http;

class Router
{
    public function __construct(
        private readonly RouterInterface $dispatcher,
        private readonly Container $container,
        private readonly MiddlewareStack $middleware,
    ) {}

    public function dispatch(Request $request): Response
    {
        // 1. Run middleware stack
        // 2. Match route
        // 3. Resolve controller from container
        // 4. Call method with typed parameters
        // 5. Return Response object
    }
}
```

### 2.4 Refactor Error Handling

```php
// SEBELUM: String-based errors
throw new \Exception("NotLogin:Halaman ini membutuhkan login");

// SESUDAH: Typed exceptions
namespace Gov2lib\Exceptions;

class AuthenticationException extends HttpException
{
    public function __construct(string $message = 'Login diperlukan')
    {
        parent::__construct(401, $message);
    }
}

class AuthorizationException extends HttpException { ... }
class ValidationException extends HttpException { ... }
class NotFoundException extends HttpException { ... }
```

### 2.5 Konfigurasi: XML -> PHP + .env

Migrasi bertahap dari XML ke PHP config:

```php
// config/database.php
return [
    'default' => env('DB_CONNECTION', 'mysql'),
    'connections' => [
        'mysql' => [
            'host' => env('DB_HOST', 'localhost'),
            'database' => env('DB_DATABASE', 'gov2core'),
            'username' => env('DB_USERNAME', 'root'),
            'password' => env('DB_PASSWORD', ''),
        ],
        'supabase' => [
            'url' => env('SUPABASE_URL'),
            'anon_key' => env('SUPABASE_ANON_KEY'),
            'service_role_key' => env('SUPABASE_SERVICE_ROLE_KEY'),
        ],
    ],
];
```

**Deliverable Fase 2:** ✅ DI Container (Container, ServiceProvider) dengan auto-wiring, 7 Interface Contracts (ConfigInterface, DatabaseInterface, SessionInterface, RouterInterface, RendererInterface, RouteResult, RouteStatus), HTTP Layer (Request, Response, Router, ExceptionHandler), Config system (AppConfig dengan .env + XML, DatabaseConfig immutable VO), Application bootstrap singleton. Fully backward compatible -- legacy globals dan XML config masih berfungsi. **Dirilis sebagai v5.0.2.**

---

## Fase 3: Frontend Modernisasi -- Vue 3 + Bootstrap 5 (Minggu 6-9)

> **Catatan revisi (4 Maret 2026):** Fase ini direvisi dari rencana awal "migrasi ke SPA murni" menjadi "modernisasi dalam arsitektur hybrid". Twig **dipertahankan** sebagai layout engine. Vue di-upgrade ke v3 tapi tetap berfungsi sebagai content renderer di dalam layout Twig. Keputusan ini diambil berdasarkan pertimbangan: kemudahan pengembangan oleh SDM daerah, kebutuhan hosting sederhana, dan dukungan layanan publik yang memerlukan server-rendered HTML.

### 3.1 Setup Build Pipeline: Vite (untuk compile Vue components)

Ganti httpVueLoader / Webpack 3 dengan Vite sebagai build tool. Output Vite adalah bundled JS yang di-include di Twig layout — **bukan** SPA standalone.

```bash
# Di root project
npm init -y
npm install vue@3 @vitejs/plugin-vue
npm install bootstrap@5 @popperjs/core
npm install -D vite
```

Struktur baru:

```
frontend/
├── src/
│   ├── main.js                 # Entry point: mount Vue app
│   ├── eventBus.js             # Mitt-based event bus (pengganti Vue 2 event bus)
│   ├── components/
│   │   ├── Gov2Table.vue       # Data table (upgrade dari gov2table)
│   │   ├── Gov2Form.vue        # Dynamic form
│   │   ├── Gov2Pagination.vue  # Pagination
│   │   ├── Gov2Search.vue      # Search
│   │   ├── Gov2Notification.vue # Notifikasi
│   │   ├── Gov2Nav.vue         # Navigation (optional, bisa tetap Twig)
│   │   └── Gov2Modal.vue       # Modal dialog
│   └── assets/
│       └── scss/               # Custom Bootstrap 5 SCSS
├── vite.config.js
└── package.json
```

**vite.config.js** — output sebagai library yang bisa di-include di Twig:

```javascript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  build: {
    outDir: '../public/dist',      // Output ke public/ agar bisa diakses web
    manifest: true,                 // Generate manifest untuk cache busting
    rollupOptions: {
      input: 'src/main.js',
    }
  }
})
```

### 3.2 Upgrade Vue 2 → Vue 3 (dalam konteks hybrid)

Vue 3 tetap di-mount pada `<div id="app">` yang disiapkan oleh Twig. **Tidak menggunakan Vue Router untuk navigasi antar halaman** — navigasi tetap server-side (klik link → PHP route → Twig render).

```javascript
// frontend/src/main.js
import { createApp } from 'vue'
import mitt from 'mitt'

// Global event bus (pengganti Vue 2 event bus)
const emitter = mitt()

// Mount Vue app pada #app yang disiapkan Twig
const app = createApp({
  // Data dari PHP diteruskan via window.__VUE_DATA__ atau vueData Twig variable
  data() {
    return window.__VUE_DATA__ || {}
  },
  created() {
    // Legacy support: jalankan vueCreated code
    if (window.__VUE_CREATED__) {
      window.__VUE_CREATED__.call(this)
    }
  },
  methods: {
    // Legacy support: merge vueMethods
    ...(window.__VUE_METHODS__ || {})
  }
})

// Register global components
import Gov2Table from './components/Gov2Table.vue'
import Gov2Pagination from './components/Gov2Pagination.vue'
import Gov2Notification from './components/Gov2Notification.vue'
import Gov2Search from './components/Gov2Search.vue'
import Gov2Modal from './components/Gov2Modal.vue'

app.component('gov2-table', Gov2Table)
app.component('gov2-pagination', Gov2Pagination)
app.component('gov2-notification', Gov2Notification)
app.component('gov2-search', Gov2Search)
app.component('gov2-modal', Gov2Modal)

// Provide event bus
app.provide('emitter', emitter)
window.eventBus = emitter  // Backward compat

app.mount('#app')
```

### 3.3 Migrasi Komponen: Options API → Composition API

Komponen dimodernisasi ke Vue 3 Composition API, tapi **tetap bekerja dalam konteks Twig**:

```vue
<!-- SEBELUM: gov2table.vue (Vue 2 Options API, loaded via httpVueLoader) -->
<script>
export default {
    name: 'gov2table',
    props: { getUrl: String, columns: Array },
    data() { return { gridData: [], currentPage: 1 } },
    methods: {
        fetchData() {
            axios.get(this.getUrl).then(res => { this.gridData = res.data })
        }
    },
    created() { this.fetchData() }
}
</script>

<!-- SESUDAH: Gov2Table.vue (Vue 3 Composition API, compiled by Vite) -->
<script setup>
import { ref, onMounted, inject } from 'vue'
import axios from 'axios'

const props = defineProps({
  getUrl: { type: String, required: true },
  columns: { type: Array, default: () => [] },
  itemPerPage: { type: Number, default: 50 }
})

const emitter = inject('emitter')
const gridData = ref([])
const currentPage = ref(1)
const loading = ref(false)

async function fetchData(page = 1) {
  loading.value = true
  try {
    const { data } = await axios.get(`${props.getUrl}/browse/${page}`)
    gridData.value = data
  } finally {
    loading.value = false
  }
}

// Listen untuk refresh event (backward compat dengan eventBus)
emitter.on('refreshTable', () => fetchData(currentPage.value))
emitter.on('pageChange', (page) => {
  currentPage.value = page
  fetchData(page)
})

onMounted(() => fetchData())
</script>
```

**Penggunaan di Twig tetap sama:**

```twig
{# apps/myapp/view/index.html — tidak berubah dari perspektif developer #}
<div id="app">
  <gov2-notification></gov2-notification>

  <gov2-table
    get-url="{{ geturl }}"
    :columns="{{ columns|json_encode }}"
    :item-per-page="{{ itemPerPage }}">
  </gov2-table>

  <gov2-pagination></gov2-pagination>
</div>
```

### 3.4 Event Bus: Vue 2 EventBus → Mitt

```javascript
// SEBELUM: Vue 2 event bus
var eventBus = new Vue()
eventBus.$emit('openNotif', data)
eventBus.$on('openNotif', handler)

// SESUDAH: Mitt event bus (Vue 3 compatible)
import mitt from 'mitt'
const emitter = mitt()
emitter.emit('openNotif', data)
emitter.on('openNotif', handler)

// Backward compat: window.eventBus tetap tersedia
// Sehingga code lama yang belum dimigrasi masih berjalan
```

### 3.5 Bootstrap 5 Migration

Perubahan kunci dari BS4 ke BS5:

1. **Hapus jQuery dependency** -- BS5 tidak butuh jQuery
2. **Update class names:**
   - `ml-*` / `mr-*` → `ms-*` / `me-*`
   - `pl-*` / `pr-*` → `ps-*` / `pe-*`
   - `float-left` / `float-right` → `float-start` / `float-end`
   - `data-toggle` → `data-bs-toggle`
   - `data-target` → `data-bs-target`
3. **Ganti Bootstrap-Vue** (Vue 2 only) dengan **native BS5 components** yang di-wrap sebagai Vue components
4. **RTL support** built-in di BS5
5. **Custom SCSS** untuk theming:

```scss
// frontend/src/assets/scss/custom.scss
$primary: #2563eb;
$enable-dark-mode: true;

@import "bootstrap/scss/bootstrap";
```

### 3.6 Update Twig Layout ke Bootstrap 5

**Twig layout dimodernisasi, bukan dihapus.** Template theme baru `cubeLayout.html` dibuat untuk menggantikan layout lama:

```twig
{# core/template/cube/cubeLayout.html #}
<!DOCTYPE html>
<html lang="id" data-bs-theme="light">
<head>
    {% block head %}
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>{% block title %}phpVB{% endblock %}</title>
        <link rel="stylesheet" href="/dist/assets/style.css">
    {% endblock %}
</head>
<body>
    <div class="d-flex vh-100">
        {% block sidebar %}{% endblock %}

        <div class="flex-grow-1 d-flex flex-column overflow-hidden">
            {% block header %}{% endblock %}

            <main class="flex-grow-1 overflow-auto p-3 p-md-4">
                <div id="app">
                    {% block content %}
                        {% for item in contents %}
                            {% include(item) %}
                        {% endfor %}
                    {% endblock %}
                </div>
            </main>

            {% block footer %}{% endblock %}
        </div>
    </div>

    {% block js %}
        <script src="/dist/assets/main.js"></script>
    {% endblock %}
</body>
</html>
```

### 3.7 Hapus httpVueLoader & jQuery

Karena Vue components sekarang di-compile Vite:

- [x] Hapus `public/js/httpVueLoader.js`
- [x] Hapus `public/js/jquery.js` (BS5 tidak butuh jQuery)
- [x] Hapus `public/js/bootstrap-vue.min.js` (tidak compatible Vue 3)
- [x] Hapus dynamic component registration di layout template lama

### 3.8 PHP-to-Vue Data Bridge (Modernisasi)

Mekanisme `$GLOBALS['vueData']` dimodernisasi menjadi lebih clean tapi **tetap backward compatible**:

```php
// SEBELUM (tetap didukung untuk backward compat):
$GLOBALS['vueData']['geturl'] = '/myapp/crud';
$GLOBALS['vueMethods'] .= 'loadData: function() { ... },';

// SESUDAH (cara baru yang direkomendasikan):
$doc->vueData('geturl', '/myapp/crud');
$doc->vueData('columns', ['id', 'nama', 'status']);
$doc->vueData('itemPerPage', 50);
```

Di Twig, data diteruskan ke Vue via `<script>`:

```twig
{# Di block js, sebelum main.js #}
<script>
  window.__VUE_DATA__ = {{ vueData|json_encode|raw }};
</script>
<script src="/dist/assets/main.js"></script>
```

**Deliverable Fase 3:** Vue 3 components compiled via Vite, Bootstrap 5 layout, jQuery dihapus, httpVueLoader dihapus. **Twig tetap sebagai layout engine.** Navigasi antar halaman tetap server-side. Arsitektur hybrid dipertahankan dan diperkuat.

---

## Fase 4: Supabase API Abstraction Layer (Minggu 10-12)

### 4.1 Arsitektur Abstraksi

```
                  ┌─────────────────────┐
                  │   Application Code  │
                  │  (Controllers/Models)│
                  └──────────┬──────────┘
                             │
                  ┌──────────▼──────────┐
                  │ DatabaseInterface    │
                  │ (Contract/Interface) │
                  └──────────┬──────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
    ┌─────────▼───┐  ┌──────▼─────┐  ┌────▼────────┐
    │ MeekroAdapter│  │SupabaseAPI │  │SupabaseSDK  │
    │ (MySQL local)│  │ (REST/PHP) │  │ (JS Client) │
    └─────────────┘  └────────────┘  └─────────────┘
```

### 4.2 PHP Supabase Client

```bash
composer require supabase/supabase-php
# Atau custom implementation via Guzzle
```

Implementasi adapter:

```php
namespace Gov2lib\Database;

use Gov2lib\Contracts\DatabaseInterface;
use GuzzleHttp\Client;

class SupabaseAdapter implements DatabaseInterface
{
    private Client $http;
    private string $url;
    private string $key;

    public function __construct(string $url, string $key, string $serviceKey)
    {
        $this->url = $url;
        $this->key = $key;
        $this->http = new Client([
            'base_uri' => $url . '/rest/v1/',
            'headers' => [
                'apikey' => $key,
                'Authorization' => 'Bearer ' . $serviceKey,
                'Content-Type' => 'application/json',
                'Prefer' => 'return=representation',
            ],
        ]);
    }

    public function query(string $table, array $filters = [], array $options = []): array
    {
        $query = $this->buildQueryString($filters, $options);
        $response = $this->http->get($table . '?' . $query);
        return json_decode($response->getBody()->getContents(), true);
    }

    public function insert(string $table, array $data): array
    {
        $response = $this->http->post($table, ['json' => $data]);
        return json_decode($response->getBody()->getContents(), true);
    }

    public function update(string $table, array $data, array $filters): array
    {
        $query = $this->buildQueryString($filters);
        $response = $this->http->patch($table . '?' . $query, ['json' => $data]);
        return json_decode($response->getBody()->getContents(), true);
    }

    public function delete(string $table, array $filters): bool
    {
        $query = $this->buildQueryString($filters);
        $this->http->delete($table . '?' . $query);
        return true;
    }

    // PostgREST filter builder
    private function buildQueryString(array $filters, array $options = []): string
    {
        $params = [];
        foreach ($filters as $column => $value) {
            $params[] = "{$column}=eq.{$value}";
        }
        if (isset($options['select'])) {
            $params[] = 'select=' . implode(',', $options['select']);
        }
        if (isset($options['order'])) {
            $params[] = 'order=' . $options['order'];
        }
        if (isset($options['limit'])) {
            $params[] = 'limit=' . $options['limit'];
        }
        if (isset($options['offset'])) {
            $params[] = 'offset=' . $options['offset'];
        }
        return implode('&', $params);
    }
}
```

### 4.3 Frontend Supabase Client

```typescript
// frontend/src/composables/useSupabase.ts
import { createClient, SupabaseClient } from '@supabase/supabase-js'
import type { Database } from '@/types/supabase'

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL
const supabaseKey = import.meta.env.VITE_SUPABASE_ANON_KEY

let client: SupabaseClient<Database> | null = null

export function useSupabase() {
  if (!client) {
    client = createClient<Database>(supabaseUrl, supabaseKey)
  }

  async function query<T>(table: string, options?: QueryOptions): Promise<T[]> {
    let q = client!.from(table).select(options?.select ?? '*')
    if (options?.filters) {
      for (const [col, val] of Object.entries(options.filters)) {
        q = q.eq(col, val)
      }
    }
    if (options?.order) q = q.order(options.order.column, { ascending: options.order.asc })
    if (options?.limit) q = q.limit(options.limit)
    if (options?.offset) q = q.range(options.offset, options.offset + (options.limit ?? 10) - 1)

    const { data, error } = await q
    if (error) throw error
    return data as T[]
  }

  return { client, query }
}
```

### 4.4 Supabase Auth Integration

Ganti JWT cookie session dengan Supabase Auth:

```typescript
// frontend/src/stores/auth.ts
import { defineStore } from 'pinia'
import { useSupabase } from '@/composables/useSupabase'

export const useAuthStore = defineStore('auth', () => {
  const { client } = useSupabase()
  const user = ref<User | null>(null)
  const session = ref<Session | null>(null)

  async function signIn(email: string, password: string) {
    const { data, error } = await client.auth.signInWithPassword({ email, password })
    if (error) throw error
    user.value = data.user
    session.value = data.session
  }

  async function signInWithKeycloak() {
    const { data, error } = await client.auth.signInWithOAuth({
      provider: 'keycloak',
      options: { redirectTo: window.location.origin + '/auth/callback' }
    })
    if (error) throw error
  }

  // Listen for auth state changes
  client.auth.onAuthStateChange((event, newSession) => {
    session.value = newSession
    user.value = newSession?.user ?? null
  })

  return { user, session, signIn, signInWithKeycloak }
})
```

### 4.5 Schema Migration: MySQL -> Supabase (PostgreSQL)

Mapping tipe data:

| MySQL | PostgreSQL (Supabase) |
|-------|----------------------|
| INT AUTO_INCREMENT | SERIAL / INT GENERATED |
| VARCHAR(n) | VARCHAR(n) / TEXT |
| ENUM('a','b') | custom_type ENUM atau CHECK constraint |
| DATETIME | TIMESTAMPTZ |
| TINYINT(1) | BOOLEAN |
| MyISAM engine | Tidak relevan (semua InnoDB-like) |

Migrasi schema via Supabase migration:

```sql
-- supabase/migrations/001_create_member.sql
CREATE TABLE public.member (
    id SERIAL PRIMARY KEY,
    account_id UUID REFERENCES auth.users(id),
    fullname TEXT NOT NULL,
    nik VARCHAR(20),
    email TEXT UNIQUE NOT NULL,
    phone VARCHAR(20),
    status TEXT DEFAULT 'active' CHECK (status IN ('active', 'inactive', 'pending')),
    role TEXT DEFAULT 'member' CHECK (role IN ('guest', 'member', 'admin', 'webmaster')),
    prov_id INT,
    kab_id INT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Row Level Security
ALTER TABLE public.member ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can read own data" ON public.member
    FOR SELECT USING (auth.uid() = account_id);

CREATE POLICY "Admins can read all" ON public.member
    FOR SELECT USING (
        EXISTS (SELECT 1 FROM public.member WHERE account_id = auth.uid() AND role = 'admin')
    );
```

### 4.6 Strategi Dual-Database (Transition Period)

Selama masa transisi, support kedua database:

```php
// config/database.php
return [
    'default' => env('DB_CONNECTION', 'mysql'), // 'mysql' atau 'supabase'
    // ...
];

// Container registration
if ($config['default'] === 'supabase') {
    $container->singleton(DatabaseInterface::class, fn() => new SupabaseAdapter(...));
} else {
    $container->singleton(DatabaseInterface::class, fn() => new MeekroAdapter(...));
}
```

**Deliverable Fase 4:** Supabase abstraction layer berfungsi di PHP dan JS, schema termigrasi ke PostgreSQL, auth via Supabase Auth, RLS policies aktif. MySQL masih bisa digunakan via config switch.

---

## Fase 5: Twig Template Modernisasi & Component Library (Minggu 13-14)

> **Catatan revisi (4 Maret 2026):** Fase ini direvisi dari "hapus legacy templates" menjadi "modernisasi template Twig". Layout tetap di Twig, template default "cube" (Bootstrap 5), template lama (bulma, bootstrap, krisna) sudah dihapus.

### 5.1 Design System dengan Bootstrap 5 SCSS

```scss
// frontend/src/assets/scss/_variables.scss
$primary:       #2563eb;
$secondary:     #64748b;
$success:       #22c55e;
$danger:        #ef4444;
$warning:       #f59e0b;
$info:          #06b6d4;

$font-family-base: 'Inter', system-ui, -apple-system, sans-serif;
$border-radius:    0.5rem;
$border-radius-lg: 0.75rem;

$enable-dark-mode: true;
$color-mode-type:  data;
```

### 5.2 Twig Layout: Template "cube"

**Layout tetap di Twig** — bukan diganti Vue. Template "cube" adalah default, berbasis Bootstrap 5. Template lama (bulma, bootstrap, krisna) sudah dihapus:

```
core/template/
├── cube/                  # Template "cube" (default, Bootstrap 5)
│   ├── cubeLayout.html    # Base layout
│   ├── cubeBody.html      # Body structure
│   ├── cubeHead.html      # Head includes
│   ├── cubeHeader.html    # Top navigation
│   ├── cubeSideNav.html   # Side navigation (responsive)
│   ├── cubeFooter.html    # Footer
│   └── cubeJS.html        # JavaScript includes + Vue mount
└── general/               # Fallback templates
```

> **Catatan:** Template dinamai sesuai nama template (misalnya "cube"), bukan nama CSS framework. Ke depannya akan ada template Bootstrap 5 lain dengan nama berbeda.

Layout "cube" mendukung responsive sidebar dan dark mode:

```twig
{# core/template/cube/cubeLayout.html #}
<!DOCTYPE html>
<html lang="id" data-bs-theme="light">
<head>
    {% block head %}
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>{% block title %}{{ pageTitle|default('phpVB') }}{% endblock %}</title>
    {% endblock %}
</head>
<body>
    <div class="d-flex vh-100">
        {% block sidebar %}
            {% include('cubeSideNav.html') %}
        {% endblock %}

        <div class="flex-grow-1 d-flex flex-column overflow-hidden">
            {% block header %}
                {% include('cubeHeader.html') %}
            {% endblock %}

            {% block titleBar %}{% endblock %}

            <main class="flex-grow-1 overflow-auto p-3 p-md-4">
                <div id="app">
                    {% block content %}
                        {% for item in contents %}
                            {% include(item) %}
                        {% endfor %}
                    {% endblock %}
                </div>
            </main>

            {% block footer %}
                {% include('cubeFooter.html') %}
            {% endblock %}
        </div>
    </div>

    {% block js %}
        {% include('cubeJS.html') %}
    {% endblock %}
</body>
</html>
```

### 5.3 Vue Component Library (dalam konteks hybrid)

Komponen UI yang dikompilasi Vite dan digunakan di dalam template Twig:

```
frontend/src/components/
├── Gov2Table.vue          # Data table (sort, filter, paginate)
├── Gov2Form.vue           # Dynamic form renderer
├── Gov2FormField.vue      # Individual form field
├── Gov2Pagination.vue     # Pagination controls
├── Gov2Modal.vue          # Modal dialog
├── Gov2Notification.vue   # Toast notifications
├── Gov2Search.vue         # Search input with debounce
├── Gov2Badge.vue          # Status badges
└── Gov2DarkToggle.vue     # Dark mode toggle
```

Penggunaan di Twig:

```twig
{# apps/myapp/view/index.html #}
<h1 class="h3 mb-3">{{ pageTitle }}</h1>

<gov2-notification></gov2-notification>

<div class="card">
  <div class="card-header d-flex justify-content-between">
    <span>Data {{ pageTitle }}</span>
    <gov2-search></gov2-search>
  </div>
  <div class="card-body">
    <gov2-table
      get-url="{{ geturl }}"
      :item-per-page="{{ itemPerPage }}">
    </gov2-table>
  </div>
  <div class="card-footer">
    <gov2-pagination></gov2-pagination>
  </div>
</div>
```

### 5.4 Dark Mode Support

Dark mode menggunakan BS5 native `data-bs-theme`:

```javascript
// frontend/src/components/Gov2DarkToggle.vue
// Toggle yang menyimpan preferensi ke localStorage
// dan set atribut data-bs-theme di <html>
```

Toggle di-render oleh Twig di header:

```twig
{# cubeHeader.html #}
<nav class="navbar navbar-expand-lg">
    ...
    <gov2-dark-toggle></gov2-dark-toggle>
    ...
</nav>
```

### 5.5 Responsive & Mobile-First

- Sidebar auto-collapse di mobile (`< 768px`) via BS5 offcanvas
- Touch-friendly tap targets (min 44px)
- Optimized table scrolling di mobile (horizontal scroll dengan `table-responsive`)
- Bottom navigation bar opsional di mobile

### 5.6 Template Lama Dihapus

Template lama (bulma, bootstrap, krisna) sudah **dihapus** dari codebase:

- `core/template/bulma/` → **DIHAPUS**
- `core/template/bootstrap/` → **DIHAPUS**
- `core/template/krisna/` → **DIHAPUS**
- `core/template/cube/` → **DEFAULT** (Bootstrap 5)
- `core/template/general/` → Fallback templates

Semua app menggunakan template "cube". Ke depannya akan ada template Bootstrap 5 lain dengan nama berbeda, tapi "cube" adalah default.

**Twig dan dependency `twig/twig` TETAP DIPERTAHANKAN.**

**Deliverable Fase 5:** Template "cube" (Bootstrap 5, responsive, dark mode), Vue component library, design system SCSS. Template lama dihapus.

---

## Fase 6: PWA Ringan -- Ekstensi Mobile & Desktop (Minggu 15-16)

> **Catatan revisi (4 Maret 2026):** PWA digunakan sebagai **ekstensi** untuk pengalaman mobile dan desktop — bukan sebagai pengganti web. Tidak menerapkan offline-first karena arsitektur hybrid membutuhkan server untuk setiap navigasi halaman. Fokus pada: installability (Add to Home Screen), asset caching untuk performa, dan push notification opsional.

### 6.1 Web App Manifest

```json
// public/manifest.json
{
  "name": "phpVB Application",
  "short_name": "phpVB",
  "description": "Government Application Platform",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#2563eb",
  "orientation": "any",
  "icons": [
    { "src": "/icons/icon-192x192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icons/icon-512x512.png", "sizes": "512x512", "type": "image/png", "purpose": "any maskable" }
  ]
}
```

### 6.2 Service Worker: Asset Caching Only

Service worker difokuskan pada caching **static assets** (CSS, JS, gambar, font) untuk mempercepat load time setelah kunjungan pertama. **Tidak** cache halaman HTML karena setiap halaman butuh server response (arsitektur hybrid).

```javascript
// public/sw.js
const CACHE_NAME = 'phpvb-assets-v1'
const ASSETS_TO_CACHE = [
  '/dist/assets/main.js',
  '/dist/assets/style.css',
  '/fonts/inter.woff2',
  '/icons/icon-192x192.png',
]

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => cache.addAll(ASSETS_TO_CACHE))
  )
})

self.addEventListener('fetch', (event) => {
  // Hanya cache static assets (CSS, JS, images, fonts)
  if (event.request.url.match(/\.(js|css|woff2?|png|jpg|svg|ico)$/)) {
    event.respondWith(
      caches.match(event.request).then((cached) => {
        return cached || fetch(event.request).then((response) => {
          const clone = response.clone()
          caches.open(CACHE_NAME).then((cache) => cache.put(event.request, clone))
          return response
        })
      })
    )
  }
})
```

### 6.3 Register Service Worker di Twig Layout

```twig
{# cubeJS.html #}
<script>
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js')
}
</script>
```

### 6.4 Offline Awareness (bukan Offline-First)

Karena setiap navigasi membutuhkan server, aplikasi tidak bisa berjalan offline penuh. Yang dilakukan adalah **menampilkan pesan yang informatif** saat koneksi terputus:

```javascript
// Di Vue app
window.addEventListener('offline', () => {
  emitter.emit('openNotif', {
    class: 'is-warning',
    notification: 'Koneksi terputus. Beberapa fitur mungkin tidak tersedia.'
  })
})

window.addEventListener('online', () => {
  emitter.emit('openNotif', {
    class: 'is-success',
    notification: 'Koneksi kembali.'
  })
})
```

### 6.5 Push Notifications (Opsional)

Push notification bisa ditambahkan menggunakan Web Push API jika backend mendukung:

```php
// PHP backend mengirim push notification
// via web-push library atau layanan pihak ketiga
```

### Yang Secara Sadar TIDAK Dilakukan

- **Offline-first / App Shell Architecture** — Membutuhkan SPA murni dan load besar di awal yang mempengaruhi behavior total aplikasi
- **IndexedDB untuk offline data** — Kompleksitas sinkronisasi tidak sepadan untuk use case government app
- **Background sync** — Arsitektur hybrid mengharuskan server aktif untuk operasi data

**Deliverable Fase 6:** PWA installable (Add to Home Screen di mobile/desktop), asset caching untuk performa, offline awareness (bukan offline-first), push notification opsional.

---

## Fase 7: Database Migration System & Finalisasi (Minggu 17-18)

### 7.1 Setup Migration System

Gunakan Supabase CLI migrations atau custom:

```bash
supabase init
supabase migration new create_initial_schema
```

Struktur:

```
supabase/
├── config.toml
├── migrations/
│   ├── 20260301000000_create_member.sql
│   ├── 20260301000001_create_privilege.sql
│   ├── 20260301000002_create_survey.sql
│   ├── 20260301000003_create_options.sql
│   └── 20260301000004_create_rls_policies.sql
└── seed.sql
```

### 7.2 MySQL 8+ Compatibility (Parallel Support)

Jika tetap support MySQL:

```sql
-- Gunakan fitur MySQL 8+
-- Window functions
SELECT *, ROW_NUMBER() OVER (PARTITION BY kab_id ORDER BY created_at DESC) as rn
FROM member;

-- Common Table Expressions
WITH active_members AS (
    SELECT * FROM member WHERE status = 'active'
)
SELECT * FROM active_members WHERE role = 'admin';

-- JSON support
ALTER TABLE options ADD COLUMN metadata JSON;
SELECT JSON_EXTRACT(metadata, '$.key') FROM options;

-- Generated columns
ALTER TABLE member ADD COLUMN full_address TEXT
    GENERATED ALWAYS AS (CONCAT(prov_name, ', ', kab_name)) STORED;
```

### 7.3 Cleanup & Removal

Hapus legacy code yang sudah digantikan:
- [ ] `core/scripts/vue/` -- Webpack 3 build pipeline (diganti Vite)
- [ ] `public/js/httpVueLoader.js` -- Runtime Vue loader (diganti Vite compile)
- [ ] `public/js/jquery.js` -- jQuery (BS5 tidak butuh)
- [ ] `public/js/bootstrap-vue.min.js` -- Bootstrap-Vue (tidak compatible Vue 3)
- [ ] `public/js/buefy.js` -- Buefy (Bulma deprecated)

**DIPERTAHANKAN** (tidak dihapus):
- `core/template/` -- Twig templates tetap menjadi layout engine
- `core/init/template.php` -- Twig initialization
- `core/lib/document.php` -- Page management (masih digunakan untuk Twig rendering)
- Dependency `twig/twig` di composer.json
- XML config files (tetap didukung bersamaan dengan .env)

### 7.4 CI/CD Pipeline

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: shivammathur/setup-php@v2
        with:
          php-version: '8.4'
      - run: composer install
      - run: composer test
      - run: composer lint

  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: cd frontend && npm ci
      - run: cd frontend && npm run type-check
      - run: cd frontend && npm run test
      - run: cd frontend && npm run build
```

### 7.5 Final Verification

- [ ] Semua endpoint API berfungsi (backward compatible)
- [ ] Auth flow (login, register, SSO) berjalan
- [ ] CRUD operations di semua modules
- [ ] PWA installable dan offline mode works
- [ ] Dark mode toggle
- [ ] Mobile responsive
- [ ] Database migration up/down
- [ ] CI/CD pipeline green
- [ ] Performance: Lighthouse score > 90

---

## Timeline Ringkasan

| Rilis | Versi | Fase | Minggu | Fokus | Effort |
|-------|-------|------|--------|-------|--------|
| **1 — Deploy Klasik** | v5.0.1 ✅ | 1 ✅ | 1-2 | PHP 8.4, tooling, testing | Medium |
| | v5.0.2 ✅ | 2 ✅ | 3-5 | Arsitektur (DI, interfaces, routing) | High |
| **2 — Deploy Baru** | v5.1.1 | 3 | 6-9 | Vue 3 + BS5 + Vite (hybrid dipertahankan) | High |
| | v5.1.2 | 4 | 10-12 | Supabase API abstraction | High |
| **3 — Incremental** | v5.2.1 | 5 | 13-14 | Twig template modernisasi + component library | Medium |
| | v5.2.2 | 6 | 15-16 | PWA ringan (installable, asset cache) | Low-Medium |
| | v5.2.3 | 7 | 17-18 | Migration system, cleanup, CI/CD | Medium |

**Total Estimasi: 18 minggu (4.5 bulan)** untuk 1 developer full-time.

> **Catatan:** Effort Fase 6 turun dari Medium ke Low-Medium karena scope PWA diperkecil (tidak ada offline-first, tidak ada App Shell Architecture). Effort Fase 3 tetap High tapi fokusnya berbeda — bukan membangun SPA, melainkan modernisasi Vue 3 + Vite dalam konteks hybrid.

---

## Risk & Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| Breaking changes di MeekroDB API | Low | MeekroDB sudah stabil dan compatible hingga PHP 8.5, tetap gunakan MeekroDB |
| Bootstrap-Vue tidak ada untuk Vue 3 | Medium | Gunakan bootstrap-vue-next atau native BS5 |
| Data loss saat migrasi MySQL->PostgreSQL | Critical | Backup penuh, test migrasi di staging dulu |
| Supabase downtime | Medium | Dual-database support, local MySQL fallback |
| Breaking changes di API endpoints | High | API versioning (/api/v1/, /api/v2/) |
| Performa menurun saat transisi | Medium | Performance monitoring, rollback plan per fase |

---

## Struktur Akhir (Post-Refactoring)

```
phpVB/
├── public/                    # Web root (Apache DocumentRoot)
│   ├── index.php              # Single entry point (page + API)
│   ├── .htaccess              # URL rewriting
│   ├── dist/                  # Vite build output (JS, CSS)
│   ├── icons/                 # PWA icons
│   ├── manifest.json          # PWA manifest
│   ├── sw.js                  # Service worker (asset cache)
│   └── img/, fonts/           # Static assets
│
├── core/
│   ├── config/                # Environment configuration
│   │   ├── config.*.xml       # Per-stage configs (tetap didukung)
│   │   └── route.xml          # Global routes
│   ├── init/                  # Bootstrap files
│   │   ├── index.php          # Main bootstrap
│   │   ├── route.php          # Route dispatcher
│   │   └── template.php       # Twig setup (DIPERTAHANKAN)
│   ├── lib/                   # Core library (Gov2lib namespace)
│   │   ├── Application.php    # Bootstrap class (v5.0.2)
│   │   ├── Container/         # DI Container
│   │   ├── Contracts/         # Interface definitions
│   │   ├── Http/              # Request, Response, Router
│   │   ├── Config/            # AppConfig, DatabaseConfig
│   │   ├── Enums/             # PHP 8.1 Enums
│   │   ├── Exceptions/        # Typed exceptions
│   │   ├── document.php       # Page management (DIPERTAHANKAN untuk Twig)
│   │   └── ...                # Other core classes
│   └── template/              # Twig themes (DIPERTAHANKAN)
│       ├── cube/              # DEFAULT: Template "cube" (Bootstrap 5)
│       └── general/           # Fallback templates
│
├── apps/                      # Application modules
│   ├── components/            # Reusable UI components
│   ├── home/                  # Default home app
│   ├── gov2login/             # Authentication
│   ├── gov2option/            # Options management
│   ├── gov2survey/            # Survey module
│   └── {your-app}/            # Custom apps (model/, view/, xml/, vue/)
│
├── frontend/                  # Vue 3 source (compiled by Vite)
│   ├── src/
│   │   ├── main.js            # Entry point: mount Vue pada #app dari Twig
│   │   ├── eventBus.js        # Mitt-based event bus
│   │   ├── components/        # Vue 3 components (Gov2Table, Gov2Form, dll)
│   │   └── assets/scss/       # Bootstrap 5 SCSS customization
│   ├── vite.config.js
│   └── package.json
│
├── supabase/                  # Supabase migrations (opsional)
│   ├── migrations/
│   └── config.toml
│
├── tests/
│   ├── Unit/
│   └── Integration/
│
├── composer.json
├── .env
└── .github/workflows/ci.yml
```

**Perbedaan kunci dari rencana awal:** Folder `frontend/` **bukan** SPA standalone. Output Vite (`public/dist/`) adalah bundled JS/CSS yang di-include oleh Twig layout. Navigasi antar halaman tetap melalui PHP routing. Vue hanya menghidupkan bagian interaktif di dalam layout yang sudah dirender Twig.

# Rencana Refactoring phpVB

**Tanggal:** 28 Februari 2026
**Target:** PHP 8.4 + Vue 3 + MySQL 8+ + Supabase API Abstraction + Bootstrap 5 + PWA

---

## Prinsip Refactoring

1. **Incremental** -- Refactor bertahap, setiap fase menghasilkan aplikasi yang tetap berjalan
2. **Backward Compatible** -- Fase awal tetap support pattern lama sambil introduce pattern baru
3. **Test-Driven** -- Setiap fase dimulai dengan menulis test, diakhiri dengan verifikasi
4. **Feature Parity** -- Tidak menambah fitur baru, fokus pada modernisasi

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

**Deliverable Fase 1:** ✅ Codebase berjalan di PHP 8.3+ (target 8.4), dependency terupdate (Guzzle 7.8, FastRoute 1.3, phpdotenv 5.6), Enums ditambahkan (UserRole, UserStatus, HttpMethod, NotificationType), typed exceptions, helper functions, testing framework (PHPUnit 11, PHPStan 2, PHP-CS-Fixer 3) siap. **Dirilis sebagai v5.0.1.**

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

## Fase 3: Frontend -- Vue 3 + Bootstrap 5 (Minggu 6-9)

### 3.1 Setup Build Pipeline Baru

Ganti Webpack 3 dengan Vite:

```bash
# Di root project
npm init -y
npm install vue@3 vue-router@4 pinia @vitejs/plugin-vue
npm install bootstrap@5 @popperjs/core
npm install -D vite typescript @vue/tsconfig
```

Struktur baru:

```
frontend/
├── src/
│   ├── main.ts                 # Entry point
│   ├── App.vue                 # Root component
│   ├── router/
│   │   └── index.ts            # Vue Router 4
│   ├── stores/
│   │   ├── auth.ts             # Pinia store: authentication
│   │   ├── notification.ts     # Pinia store: notifications
│   │   └── crud.ts             # Pinia store: generic CRUD
│   ├── composables/
│   │   ├── useApi.ts           # Axios/fetch wrapper
│   │   ├── useCrud.ts          # CRUD operations composable
│   │   ├── useAuth.ts          # Auth state composable
│   │   └── useSupabase.ts      # Supabase client composable
│   ├── components/
│   │   ├── common/             # Shared components (table, form, pagination)
│   │   ├── layout/             # Header, Sidebar, Footer
│   │   └── ui/                 # Button, Modal, Toast, etc.
│   ├── modules/
│   │   ├── home/               # Home module
│   │   ├── auth/               # Login/register (ex gov2login)
│   │   ├── survey/             # Survey module (ex gov2survey)
│   │   ├── pipeline/           # Pipeline module (ex gov2pipe)
│   │   └── options/            # Options module (ex gov2option)
│   ├── types/
│   │   └── index.ts            # TypeScript type definitions
│   └── assets/
│       └── scss/               # Custom Bootstrap 5 SCSS
├── public/
│   ├── manifest.json           # PWA manifest (fase 6)
│   └── sw.js                   # Service worker (fase 6)
├── index.html
├── vite.config.ts
├── tsconfig.json
└── package.json
```

### 3.2 Migrasi Komponen Vue 2 -> Vue 3

Konversi setiap komponen dari Options API ke Composition API + TypeScript:

```vue
<!-- SEBELUM: gov2table.vue (Vue 2 Options API) -->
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

<!-- SESUDAH: Gov2Table.vue (Vue 3 Composition API + TypeScript) -->
<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useApi } from '@/composables/useApi'

interface Props {
  getUrl: string
  columns: Column[]
}

const props = defineProps<Props>()
const { get } = useApi()
const gridData = ref<Record<string, unknown>[]>([])
const currentPage = ref(1)

async function fetchData() {
  const { data } = await get<Record<string, unknown>[]>(props.getUrl)
  gridData.value = data
}

onMounted(fetchData)
</script>
```

### 3.3 State Management: Event Bus -> Pinia

```typescript
// SEBELUM: Global event bus
const eventBus = new Vue()
eventBus.$emit('openNotif', data)
eventBus.$on('openNotif', handler)

// SESUDAH: Pinia store
// stores/notification.ts
import { defineStore } from 'pinia'

export const useNotificationStore = defineStore('notification', () => {
  const notifications = ref<Notification[]>([])

  function show(message: string, variant: 'success' | 'error' | 'warning') {
    notifications.value.push({ id: Date.now(), message, variant })
  }

  function dismiss(id: number) {
    notifications.value = notifications.value.filter(n => n.id !== id)
  }

  return { notifications, show, dismiss }
})
```

### 3.4 Bootstrap 5 Migration

Perubahan kunci dari BS4 ke BS5:

1. **Hapus jQuery dependency** -- BS5 tidak butuh jQuery
2. **Update class names:**
   - `ml-*` / `mr-*` -> `ms-*` / `me-*`
   - `pl-*` / `pr-*` -> `ps-*` / `pe-*`
   - `float-left` / `float-right` -> `float-start` / `float-end`
   - `data-toggle` -> `data-bs-toggle`
   - `data-target` -> `data-bs-target`
3. **Ganti Bootstrap-Vue** (Vue 2 only) dengan **bootstrap-vue-next** atau native BS5 components
4. **RTL support** built-in di BS5
5. **Custom SCSS** untuk theming:

```scss
// frontend/src/assets/scss/custom.scss
$primary: #0d6efd;
$enable-dark-mode: true;

@import "bootstrap/scss/bootstrap";

// Custom component styles
@import "./components/sidebar";
@import "./components/navbar";
@import "./components/table";
```

### 3.5 Migrasi Template: Twig -> Vue SPA

Transisi bertahap dari server-rendered Twig ke Vue SPA:

**Tahap A (Minggu 6-7):** Vue components menggantikan Twig blocks

```
// Layout utama masih Twig, tapi content area jadi Vue
<div id="app">
  <router-view></router-view>  <!-- Vue Router handles content -->
</div>
```

**Tahap B (Minggu 8):** Full SPA -- Twig hanya serve `index.html`

```php
// public/index.php -- simplified
if ($request === 'api') {
    // API endpoints return JSON
    header("Content-type: application/json");
    echo json_encode($response);
} else {
    // Serve Vue SPA
    readfile(__DIR__ . '/dist/index.html');
}
```

**Tahap C (Minggu 9):** Hapus Twig templates, semua rendering di Vue.

### 3.6 Hapus httpVueLoader

Semua komponen sekarang di-compile Vite. Hapus runtime loading:

- Hapus `public/js/httpVueLoader.js`
- Hapus dynamic component registration di `bs4Layout.html`
- Semua import via ES modules di Vite

**Deliverable Fase 3:** Frontend Vue 3 + TypeScript + Pinia + Bootstrap 5 + Vite. Semua komponen termigrasi, jQuery dihapus, SPA routing aktif.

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

## Fase 5: Bootstrap Template Improvement (Minggu 13-14)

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

### 5.2 Layout System Baru

Ganti layout Twig (bs4Layout) dengan Vue components:

```vue
<!-- frontend/src/components/layout/AppLayout.vue -->
<template>
  <div class="d-flex vh-100" :data-bs-theme="colorMode">
    <AppSidebar :collapsed="sidebarCollapsed" @toggle="toggleSidebar" />
    <div class="flex-grow-1 d-flex flex-column overflow-hidden">
      <AppHeader @toggle-sidebar="toggleSidebar" />
      <main class="flex-grow-1 overflow-auto p-3 p-md-4">
        <router-view v-slot="{ Component }">
          <transition name="fade" mode="out-in">
            <component :is="Component" />
          </transition>
        </router-view>
      </main>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import AppSidebar from './AppSidebar.vue'
import AppHeader from './AppHeader.vue'
import { useColorMode } from '@/composables/useColorMode'

const sidebarCollapsed = ref(false)
const { colorMode } = useColorMode()

function toggleSidebar() {
  sidebarCollapsed.value = !sidebarCollapsed.value
}
</script>
```

### 5.3 Component Library

Buat reusable UI components yang konsisten:

```
frontend/src/components/ui/
├── GovTable.vue          # Data table (sort, filter, paginate)
├── GovForm.vue           # Dynamic form renderer
├── GovFormField.vue      # Individual form field
├── GovPagination.vue     # Pagination controls
├── GovModal.vue          # Modal dialog
├── GovToast.vue          # Toast notifications
├── GovBreadcrumb.vue     # Breadcrumb navigation
├── GovCard.vue           # Content card
├── GovDropdown.vue       # Dropdown menu
├── GovBadge.vue          # Status badges
└── GovSearch.vue         # Search input with debounce
```

### 5.4 Dark Mode Support

```typescript
// frontend/src/composables/useColorMode.ts
export function useColorMode() {
  const colorMode = ref<'light' | 'dark'>(
    localStorage.getItem('color-mode') as 'light' | 'dark' ?? 'light'
  )

  function toggle() {
    colorMode.value = colorMode.value === 'light' ? 'dark' : 'light'
    document.documentElement.setAttribute('data-bs-theme', colorMode.value)
    localStorage.setItem('color-mode', colorMode.value)
  }

  return { colorMode, toggle }
}
```

### 5.5 Responsive & Mobile-First

- Sidebar auto-collapse di mobile (`< 768px`)
- Touch-friendly tap targets (min 44px)
- Swipe gesture untuk sidebar toggle
- Optimized table scrolling di mobile (horizontal scroll)
- Bottom navigation bar di mobile

### 5.6 Hapus Legacy Templates

Setelah Vue SPA selesai:
- Hapus `core/template/bootstrap/` (30+ Twig files)
- Hapus `core/template/bulma/`
- Hapus `core/template/krisna/`
- Hapus `core/template/cube/`
- Hapus `core/init/template.php`
- Hapus dependency `twig/twig` dari composer

**Deliverable Fase 5:** Desain system Bootstrap 5 dengan SCSS customization, Vue component library, dark mode, responsive mobile-first layout.

---

## Fase 6: PWA Implementation (Minggu 15-16)

### 6.1 Web App Manifest

```json
// frontend/public/manifest.json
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
    { "src": "/icons/icon-72x72.png", "sizes": "72x72", "type": "image/png" },
    { "src": "/icons/icon-96x96.png", "sizes": "96x96", "type": "image/png" },
    { "src": "/icons/icon-128x128.png", "sizes": "128x128", "type": "image/png" },
    { "src": "/icons/icon-144x144.png", "sizes": "144x144", "type": "image/png" },
    { "src": "/icons/icon-192x192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icons/icon-384x384.png", "sizes": "384x384", "type": "image/png" },
    { "src": "/icons/icon-512x512.png", "sizes": "512x512", "type": "image/png", "purpose": "any maskable" }
  ]
}
```

### 6.2 Service Worker dengan Vite PWA Plugin

```bash
npm install vite-plugin-pwa -D
```

```typescript
// vite.config.ts
import { VitePWA } from 'vite-plugin-pwa'

export default defineConfig({
  plugins: [
    vue(),
    VitePWA({
      registerType: 'autoUpdate',
      workbox: {
        globPatterns: ['**/*.{js,css,html,ico,png,svg,woff2}'],
        runtimeCaching: [
          {
            urlPattern: /^https:\/\/.*\.supabase\.co\/rest\/v1\/.*/i,
            handler: 'NetworkFirst',
            options: {
              cacheName: 'api-cache',
              expiration: { maxEntries: 100, maxAgeSeconds: 300 },
            },
          },
          {
            urlPattern: /^https:\/\/.*\.supabase\.co\/storage\/.*/i,
            handler: 'CacheFirst',
            options: {
              cacheName: 'storage-cache',
              expiration: { maxEntries: 50, maxAgeSeconds: 86400 },
            },
          },
        ],
      },
    }),
  ],
})
```

### 6.3 Offline Support Strategy

```typescript
// frontend/src/composables/useOffline.ts
export function useOffline() {
  const isOnline = ref(navigator.onLine)

  window.addEventListener('online', () => { isOnline.value = true; syncQueue() })
  window.addEventListener('offline', () => { isOnline.value = false })

  // Queue operations saat offline
  async function queueOperation(operation: PendingOperation) {
    const queue = JSON.parse(localStorage.getItem('offline-queue') ?? '[]')
    queue.push({ ...operation, timestamp: Date.now() })
    localStorage.setItem('offline-queue', JSON.stringify(queue))
  }

  // Sync saat kembali online
  async function syncQueue() {
    const queue = JSON.parse(localStorage.getItem('offline-queue') ?? '[]')
    for (const op of queue) {
      try {
        await executeOperation(op)
      } catch (e) {
        console.error('Sync failed:', e)
        break
      }
    }
    localStorage.removeItem('offline-queue')
  }

  return { isOnline, queueOperation }
}
```

### 6.4 App Shell Architecture

```
Cache Layers:
1. App Shell (HTML, CSS, JS) -- CacheFirst, immutable
2. API Data -- NetworkFirst, 5 min cache
3. Static Assets (images, fonts) -- CacheFirst, 24h cache
4. User Data -- IndexedDB for offline access
```

### 6.5 Push Notifications (Optional)

```typescript
// Supabase Realtime + Web Push API
const { client } = useSupabase()

client
  .channel('notifications')
  .on('postgres_changes', {
    event: 'INSERT',
    schema: 'public',
    table: 'notifications',
    filter: `user_id=eq.${userId}`
  }, (payload) => {
    showNotification(payload.new)
  })
  .subscribe()
```

**Deliverable Fase 6:** PWA fully functional -- installable, offline capable, app shell cached, API caching, optional push notifications.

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

Hapus legacy code:
- [ ] `core/template/` -- Semua Twig templates
- [ ] `core/scripts/vue/` -- Webpack 3 build pipeline
- [ ] `public/js/httpVueLoader.js`
- [ ] `public/js/jquery.js`
- [ ] `public/js/bootstrap-vue.min.js`
- [ ] `public/js/buefy.js`
- [ ] `core/lib/document.php` -- Diganti TemplateInterface
- [ ] `core/lib/dsnSource.php` -- Diganti DatabaseManager
- [ ] `core/lib/DBConnector.php` -- Diganti adapter pattern
- [ ] Semua XML config files (jika sudah full migrasi ke .env + PHP config)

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
| **1 — Deploy Klasik** | v5.0.1 ✅ | 1 ✅ | 1-2 | PHP 8.3+, tooling, testing | Medium |
| | v5.0.2 ✅ | 2 ✅ | 3-5 | Arsitektur (DI, interfaces, routing) | High |
| **2 — Deploy Baru** | v5.1.1 | 3 | 6-9 | Vue 3 + Bootstrap 5 + Vite | High |
| | v5.1.2 | 4 | 10-12 | Supabase API abstraction | High |
| **3 — Incremental** | v5.2.1 | 5 | 13-14 | Bootstrap template improvement | Medium |
| | v5.2.2 | 6 | 15-16 | PWA implementation | Medium |
| | v5.2.3 | 7 | 17-18 | Migration system, cleanup, CI/CD | Medium |

**Total Estimasi: 18 minggu (4.5 bulan)** untuk 1 developer full-time.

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
├── public/
│   └── index.php              # API entry point only
├── core/
│   ├── Config/                # PHP config files + .env loader
│   ├── Contracts/             # Interface definitions
│   ├── Database/              # Database adapters (MySQL, Supabase)
│   ├── Http/                  # Request, Response, Middleware, Router
│   ├── Session/               # Auth session handlers
│   ├── Exceptions/            # Typed exception classes
│   └── Support/               # Helpers, utilities
├── apps/
│   ├── Auth/                  # (ex gov2login) -- controllers & models
│   ├── Survey/                # (ex gov2survey)
│   ├── Pipeline/              # (ex gov2pipe)
│   ├── Options/               # (ex gov2option)
│   └── Home/
├── frontend/                  # Vue 3 SPA
│   ├── src/
│   │   ├── components/
│   │   ├── composables/
│   │   ├── modules/
│   │   ├── stores/
│   │   ├── router/
│   │   └── types/
│   ├── public/
│   │   ├── manifest.json
│   │   └── icons/
│   ├── vite.config.ts
│   └── package.json
├── supabase/
│   ├── migrations/
│   └── config.toml
├── tests/
│   ├── Unit/
│   └── Integration/
├── composer.json
├── .env
└── .github/workflows/ci.yml
```

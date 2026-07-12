# Modern Layer — HTTP Kernel `Gov2lib\Http`

Sejak **Fase 2.5 (v2.5.0**, Redmine gov2 #6105**)** layer modern `Gov2lib\Http` **ter-wire ke lifecycle request produksi** — bukan lagi arsitektur paralel yang hanya lolos unit test. Wiring memakai pendekatan **minimalis parity-first**: class modern *membungkus* dispatcher lama, handler/controller app tetap mengeksekusi jalur legacy (`$doc`/`$self`/superglobals tidak dihapus).

## Lifecycle Request (sejak v2.5.0)

```
public/index.php
  └── core/init/index.php
        ├── core/config/index.php        → STAGE + $config (XML per stage)
        ├── vendor/autoload.php
        ├── $doc = new Gov2lib\document
        ├── core/init/route.php
        │     ├── $httpRequest = Gov2lib\Http\Request::createFromGlobals()   ← ★ baru
        │     ├── set_exception_handler(Gov2lib\Http\ExceptionHandler)       ← ★ baru
        │     ├── (preprocessing URI legacy: qs-append, rawurldecode, pageID)
        │     ├── $gov2Router = new Gov2lib\Http\Router(webroot)             ← ★ baru
        │     │     route.xml core + app didaftarkan → dispatch(method, uri)
        │     └── RouteResult FOUND → instansiasi handler legacy
        │           ($self = new App\{app}\model\{class}; ses/opt/sur)
        ├── core/init/template.php        → Twig + error page mapping
        └── eksekusi controller ($self->$cmd($payload))
  └── render: $doc->render() (page) ATAU echo json_encode (ajax)
```

Yang **tidak berubah**: seluruh preprocessing URI legacy (append query-string ke path, `rawurldecode`, resolusi `pageID`/`scriptID`/`cmdID`, fallback `pageIDFromConfig`), instansiasi handler/controller, `gov2session`, templating, dan jalur output. Superglobals (`$_GET`/`$_POST`/`$_SERVER`) tetap tersedia untuk kode legacy.

## Class per Class

### `Gov2lib\Http\Request`

Dibangun sekali per request di `core/init/route.php` dari superglobals (`createFromGlobals()`); jadi sumber `$httpMethod`, `$uri`, deteksi ajax (`Accept: application/json`), dan deteksi webservice (User-Agent curl).

API utama: `input()`, `query()`, `post()`, `cookie()`, `server()`, `header()`, `isAjax()`, `isMethod()`, `all()`, `getPayload()`, `getCommand()`, `files()`, `hasFile()`; properti readonly `method`, `uri`, `pageId`, `scriptId`, `commandId`.

Kode baru dianjurkan menerima `Request` (atau membaca `$GLOBALS['httpRequest']`) alih-alih menyentuh superglobals langsung.

### `Gov2lib\Http\Router`

Membungkus FastRoute. Route dideklarasikan tetap di XML (`core/config/route.xml` + `apps/{app}/xml/route.xml`) — didaftarkan **tanpa prefix webroot**; Router yang men-strip webroot dari URI masuk (ekuivalen dengan pola lama yang me-register `webroot+uri`).

- `dispatch(method, uri)` → `RouteResult` (`status: RouteStatus`, `handler`, `controller`, `vars`, `pageId`, `scriptId`, `commandId`).
- **Normalisasi URI** (v2.5.0): query string dibuang, slash ganda/trailing dirapikan sebelum matching — `///api/users//` match `/api/users`.
- `addRoute()` menerima **satu method atau array method** (paritas route.xml lapangan yang punya beberapa `<method>` per route); entri XML tak lengkap dilewati (dead route di pola lama, tidak mematikan app).
- Handler `Gov2lib\*` di-map ke controller pasangannya (`loginHandler → Gov2lib\login`, dst) — mapping sama dengan switch legacy.

### `Gov2lib\Http\ExceptionHandler`

Terdaftar via `set_exception_handler()` sebagai **safety net exception tak tertangkap**:

- Request ajax (`Accept: application/json`) → JSON `{"success":false,"error":{code,message}}` + `http_response_code` sesuai kode.
- Request page → halaman error HTML rapi (stack trace hanya saat STAGE `dev`).
- Format pesan legacy `"Kode:Pesan"` dikenali (`parseLegacyMessage`, kode wajib bilangan bulat — `404.5` ditolak).

**Jalur legacy tetap jalan lebih dulu**: try/catch existing → `$doc->exceptionHandler(string)` → error page via `template.php` (lihat [Error Pages](17-Error-Pages)). ExceptionHandler global hanya menangkap yang dulu berakhir *fatal mentah PHP*.

**Sengaja TIDAK didaftarkan sebagai error handler PHP** (warning/notice) — kode legacy bergantung pada toleransi warning; mengubahnya = melanggar parity.

### `Gov2lib\Http\Response`

Helper respons untuk **kode baru** (`json()`, `html()`, `redirect()`, `error()/success()`, `setCorsHeaders()`), dipakai antara lain oleh ExceptionHandler. **Sengaja belum dipasang di jalur output ajax legacy** (`public/index.php`): output legacy `echo json_encode($response)` berbeda byte dari `Response::json()` (escape slashes vs `JSON_UNESCAPED_SLASHES`; header `Content-type:application/json` tanpa charset) — menggantinya akan melanggar parity byte-identik. Migrasi jalur output menyusul di fase berikutnya bila diputuskan.

### `Gov2lib\Application` + `Container`

Bootstrap OOP penuh + DI container — **tersedia namun belum menggantikan bootstrap prosedural** (`core/init/*.php`). Sesuai keputusan desain Fase 2.5: DI menyusul **organik** (dipakai class baru dulu), bukan big-bang.

## Jaminan Parity & Golden Harness

Gate Fase 2.5 dinyatakan lolos dengan bukti:

- **Golden parity 21/21 byte-identik** pre vs post wiring — `tests/golden/golden.sh` (`record` → fixtures, `verify` → diff) meliputi halaman FILE, CRUD SQL (page + JSON POST), alur gov2login, tier REST `gov2gajah` (page + JSON), plus jalur error 404/legacy redirect.
- Suite PHPUnit 203 test: failure pre-existing 4 → 1 (dua bug `RouterTest` + float-code `ResponseTest` diperbaiki; sisa `UserRoleEnumTest` di luar scope).
- Smoke tier FILE dan `/gov2gajah` 200.

Perubahan perilaku yang **disengaja** (konsekuensi fix Router yang diwajibkan gate):

| Kasus | Sebelum | Sesudah |
|-------|---------|---------|
| URI trailing/double-slash (`/home/crud/`, `//home//crud`) | 404 | 200 (dinormalisasi) |
| Exception tak tertangkap (mis. TypeError di controller) | Fatal HTML mentah PHP | Halaman error rapi / JSON 500 sesuai Accept |
| JSON error uncaught (ajax) | — | `http_response_code` = kode error (bukan 200) |

## Menjalankan Golden Harness

```bash
# server smoke (STAGE=local via host localhost)
cd public && php -S localhost:8899 &

# rekam fixture pada kondisi baseline
tests/golden/golden.sh record

# ... ubah kode ...

# verifikasi byte-identik
tests/golden/golden.sh verify
```

Butuh `apps/home/xml/dsnSource.local.xml` (MySQL lokal, tabel `daftar_aset`) dan `apps/gov2gajah/xml/dsnSource.local.xml` (driver supabase); tanpa DSN gajah, dua kasus `gajah_*` bisa dilewati via `GOLDEN_SKIP`.

## Frontend Modern (Fase 3)

Layer modern sisi **frontend** (Vue 3 + Vite, v3.0.1) didokumentasikan terpisah di [Frontend Build](23-Frontend-Build) — golden harness yang sama dipakai untuk menjaga parity respons saat swap asset frontend (#6118).

## Referensi

- [Architecture](03-Architecture) — gambaran framework
- [Data Tiers](21-Data-Tiers) — datasource FILE/SQL/REST (final v2.0.6, tidak disentuh Fase 2.5)
- [Error Pages](17-Error-Pages) — mapping error legacy → HTTP status
- Redmine gov2 #6105 — journal lengkap gate Fase 2.5 (golden, commit, keputusan parity)

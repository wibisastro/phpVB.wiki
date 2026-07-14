# Fitur Options (Pengaturan)

Dokumentasi fitur **Options** pada phpVB Framework — sistem penyimpanan konfigurasi per-aplikasi yang dapat diakses melalui panel Pengaturan di sidebar.

## Mengapa Options?

Sebuah aplikasi sering membutuhkan beberapa ketentuan awal yang dipakai seterusnya dalam memproses data dari input — misalnya tahun aktif, bulan laporan, flag fitur, atau parameter koneksi layanan eksternal. Konfigurasi ini disimpan dalam bentuk key-value di dalam menu pengaturan. Dalam banyak aplikasi menu pengaturan ini biasa dinamakan Preferences atau Options.

Aplikasi yang akan bekerja perlu membaca nilai-nilai yang disimpan di dalam pengaturan ini melalui API yang disediakan oleh `Gov2lib\gov2option`.

## Konsep Dasar

### Dua Jenis Entri

| Type | Deskripsi | Contoh |
|------|-----------|--------|
| `option` | Konfigurasi parameter aplikasi | Tahun aktif, Bulan laporan |
| `service` | Layanan eksternal (URL, token, credential) | API key, endpoint URL |

### Hierarki Dua Level

Setiap konfigurasi disusun dalam dua level:

```
Level 1 — Cluster (kelompok)
└── Level 2 — Option (item nilai)
```

Contoh:
```
Cluster: "Tahun dan Bulan"
├── Option: Tahun  (type: text, value: "2025")
└── Option: Bulan  (type: text, value: "03")
```

### Type Field per Level

Field `type` pada form setup dibatasi per level:

| Level | Type yang boleh dipilih | Keterangan |
|-------|------------------------|-----------|
| Level 1 (cluster) | `option`, `service` | Menentukan apakah cluster masuk Options atau Services |
| Level 2 (item) | `text`, `textbox`, `radio`, `checkbox` | Tipe input untuk mengisi nilai |

**Level 1 — Cluster types:**

| Type | Deskripsi |
|------|-----------|
| `option` | Cluster konfigurasi — muncul di daftar Options |
| `service` | Cluster layanan eksternal — muncul di daftar Services |

**Level 2 — Item input types:**

| Type | Deskripsi |
|------|-----------|
| `text` | Input satu baris teks |
| `textbox` | Textarea multi-baris |
| `radio` | Pilih satu dari banyak opsi dalam cluster |
| `checkbox` | Pilih banyak dari banyak opsi dalam cluster |

## Rantai Resolusi Nilai — 4 Sumber

Sejak redesign gov2options (#6134), `get()`/`getAll()`/`val()` menyelesaikan nilai melalui rantai preseden:

```
pinned JSON (per-portal)  >  DB (tabel options)  >  REST gajah  >  factory XML
```

| Sumber | Bentuk | Penulis | Lokasi |
|--------|--------|---------|--------|
| Pinned JSON | Envelope `{gov2options: "1.0", meta, rows}` | Mesin (hasil save-to-lower-tier) | Cache lokal `{GOV2_VAR_DIR \| tmp/gov2var}/options/{dsn}/{app}.json` — system of record: kambing |
| DB | Tabel `options` (rename ke `gov2_options` menyusul) | Admin via UI Pengaturan | Database portal |
| REST gajah | PostgREST (tabel `options` di Postgres) | Mesin/admin gajah | `gajah.*` — hanya app driver `supabase` (kredensial `<url>`/`<key>` dari entri DSN) |
| Factory XML | `<options><cluster><item/></cluster></options>` | Developer app (human-authored) | `apps/{app}/xml/options.xml` |

Aturan main:

- **Short-circuit per-sumber per-MVC** — bila pinned file sebuah app tersedia dan valid, ia menjadi satu-satunya sumber untuk app itu; entry miss **tidak** jatuh ke tier bawah.
- **Pengecualian: `get()` tanpa key `app`** (pencarian lintas-app legacy, dulunya `SELECT` tanpa filter app) — resolusi berjenjang: scope current → pinned `home` → tier bawah (DB/XML). Menjaga BC pemakai lama seperti `krisna_*`.
- **Format = sinyal**: `.xml` ditulis manusia dan read-only bagi runtime; `.json` ditulis mesin dan tidak pernah diedit tangan.
- Pinned invalid (JSON korup, versi ≠ `1.0`, `meta.app` tidak cocok, row tidak membawa semua kolom options) → warning ke error_log + fall-through, bukan fatal.
- **REST gajah** (app driver `supabase`): gagal jaringan/HTTP **atau nol rows** untuk app tsb → fall-through ke factory XML + warning (gajah tanpa entri app ≠ app tanpa config — jaminan boot ter-konfigurasi). Hasil di-memo per app per request.
- Cache pinned lokal **disposable** — boleh dihapus kapan pun, diregenerasi dari kambing (slice C); gagal baca diperlakukan sama dengan tidak ada.
- **Autoregistrasi MVC** hanya menulis saat tier efektif = SQL (`sqlTierEffective()`: driver `meekro` dan tanpa pinned aktif) — mencegah INSERT berulang ke DB yang tidak sedang terbaca.
- Portal tanpa pinned berperilaku persis seperti sebelumnya (DB > XML) — **BC aman di hari upgrade**.

### API Baca: `val()` (disarankan) dan `get()`

```php
// Scope MVC saat ini ($GLOBALS['pageID']); entry tak ada → fallback otomatis ke home
$tahun = $self->opt->val('Tahun');

// Cross-calling: baca entry milik MVC lain
$label = $self->opt->val('label', 'home');

// get() lama tetap (BC) — filter bebas bergaya WHERE
$row = $self->opt->get(['app' => $pageID, 'nama' => 'Tahun']);
```

`val(string $entry, ?string $app = null): ?string` mengembalikan `value` item **level 2** by `nama`. Urutan resolusi scope: `$app` eksplisit > `$pageID` > fallback `home`. **Shadowing lokal-menang**: entry yang *ada* di scope lokal menang — termasuk saat nilainya `null` (keberadaan entry yang menentukan, bukan isinya).

## URL Pattern

### Portal (Host App)

Diakses oleh admin/user melalui portal utama:

| Fungsi | URL |
|--------|-----|
| Setup definitions (options & services) | `/{pageID}/options/setup` atau `/{pageID}/services/setup` |
| Isi nilai options | `/{pageID}/options/view` |
| Isi nilai services | `/{pageID}/services/view_services` |

> `{pageID}` adalah nama app portal, misalnya `sipepi`.

> **Catatan:** URL setup untuk options dan services mengarah ke halaman yang sama (iframe yang sama). Perbedaan options vs services ditentukan oleh field `type` saat tambah cluster (level 1): pilih `option` untuk Options, pilih `service` untuk Services.

### Backend (gov2option App)

Di-render dalam iframe oleh portal:

| Fungsi | URL |
|--------|-----|
| Setup CRUD | `/gov2option/{pageID}/setup` |
| View/isi nilai options | `/gov2option/{pageID}/view` |
| View/isi nilai services | `/gov2option/{pageID}/view_services` |

## Alur Kerja

### 1. Setup Options (Webmaster)

Webmaster mendefinisikan cluster dan option item:

```
Buka /{pageID}/options/setup
  → Gov2lib\optionsHandler (auth: webmaster)
  → render option_setup.html
  → <iframe src="/gov2option/{pageID}/setup">
  → gov2option\model\option (CRUD table)
```

Di halaman setup, webmaster dapat:
- Tambah cluster (level 1) — pilih type `option` (untuk Options) atau `service` (untuk Services)
- Tambah option item (level 2) — pilih type input: `text`, `textbox`, `radio`, atau `checkbox`

Form secara otomatis membatasi pilihan type berdasarkan level yang sedang aktif:
- Di level 1: hanya `option` dan `service` yang bisa dipilih
- Di level 2: hanya `text`, `textbox`, `radio`, `checkbox` yang bisa dipilih (`option`/`service` di-disable)

### 2. Isi Nilai Options (Admin)

Admin mengisi nilai aktual dari options yang sudah didefinisikan:

```
Sidebar Pengaturan → offcanvas → klik nama app
  → /{pageID}/options/view
  → Gov2lib\optionsHandler (auth: webmaster)
  → render option_view.html
  → <iframe src="/gov2option/{pageID}/view">
  → gov2option\model\option → option_view.html
  → Vue component gov2option menampilkan form accordion
```

Form ditampilkan dalam accordion per cluster. Admin mengisi nilai dan klik **Save**.

### 3. Baca Nilai dari Aplikasi

Aplikasi lain membaca nilai options melalui `Gov2lib\gov2option` (lihat bagian **API Baca** di atas):

```php
// Di controller aplikasi — scope MVC saat ini, fallback otomatis ke home
$value = $self->opt->val('nama_option');

// Cross-calling ke MVC lain
$value = $self->opt->val('nama_option', 'app_lain');
```

## Panel Pengaturan di Sidebar (Cube Theme)

### Tampilan Sidebar

Sidebar cube theme menampilkan item "Pengaturan" dengan ikon gear, hanya untuk user yang sudah login:

```twig
{# cubeSideNav.html #}
{% if _SESSION['account_id'] %}
<li>
  <a href="#" data-bs-toggle="offcanvas" data-bs-target="#optionsOffcanvas">
    <i class="bi bi-gear"></i>
    <span class="menu-text">Pengaturan</span>
  </a>
</li>
{% endif %}
```

### Offcanvas Panel

Klik "Pengaturan" membuka Bootstrap 5 Offcanvas dari kanan. Offcanvas berada di dalam `#app` div agar Vue bisa merender komponen:

```html
<!-- cubeLayout.html -->
<div class="offcanvas offcanvas-end" id="optionsOffcanvas">
  <div class="offcanvas-header">
    <h6><i class="bi bi-gear me-2"></i>Pengaturan</h6>
  </div>
  <div class="offcanvas-body p-0">
    <cube-menu-settings></cube-menu-settings>
  </div>
</div>
```

### Vue Component: cube-menu-settings

File: `apps/gov2option/vue/cube-menu-settings.vue`

Komponen ini:
1. Fetch data dari `/gov2option/index/getList` saat dibuat (`created`) dan setiap kali offcanvas dibuka (`show.bs.offcanvas` event)
2. Menampilkan daftar app dalam dua accordion: **Options** dan **Services**
3. Link ke `/{app}/options/view` untuk options, `/{app}/services/view_services` untuk services

```javascript
// Registrasi di cubeLayout.html
'cube-menu-settings': httpVueLoader('{{ webroot }}/gov2option/vue/cube-menu-settings.vue')
```

**Data refresh otomatis:** setiap kali offcanvas dibuka, `loadData()` dipanggil ulang sehingga daftar selalu up-to-date.

### API: getList

`GET /gov2option/index/getList`

Mengembalikan daftar app yang punya options/services aktif (status='ON'). Baik options maupun services bersifat **per-app** — setiap app punya konfigurasi sendiri:

```json
{
  "options": [
    {"app": "sipepi"},
    {"app": "etravel"}
  ],
  "services": [
    {"app": "simpeg"}
  ]
}
```

Query yang dijalankan:
```sql
-- Options
SELECT DISTINCT(app) FROM options
WHERE level=1 AND type='option' AND UPPER(status)='ON'

-- Services
SELECT DISTINCT(app) FROM options
WHERE level=1 AND type='service' AND UPPER(status)='ON'
```

## Database

### DDL Tabel `options`

File: `apps/gov2option/sql/options_table.sql`

```sql
CREATE TABLE IF NOT EXISTS `options` (
  `id`          INT(11) NOT NULL AUTO_INCREMENT,
  `app`         VARCHAR(64) NOT NULL DEFAULT '',
  `type`        VARCHAR(32) NOT NULL DEFAULT '',
  `level`       TINYINT(4) NOT NULL DEFAULT 1,
  `level_label` VARCHAR(32) NOT NULL DEFAULT 'cluster',
  `privilege`   VARCHAR(32) NOT NULL DEFAULT 'member',
  `parent_id`   INT(11) NOT NULL DEFAULT 0,
  `nama`        VARCHAR(128) NOT NULL DEFAULT '',
  `keterangan`  VARCHAR(255) DEFAULT NULL,
  `status`      VARCHAR(8) NOT NULL DEFAULT 'on',
  `value`       VARCHAR(255) DEFAULT NULL,
  `created_by`  VARCHAR(64) DEFAULT NULL,
  `created_at`  DATETIME DEFAULT CURRENT_TIMESTAMP,
  `modify_by`   VARCHAR(64) DEFAULT NULL,
  `modify_at`   DATETIME DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `idx_app_level_type_status` (`app`, `level`, `type`, `status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### Kolom Penting

| Kolom | Deskripsi |
|-------|-----------|
| `app` | Nama app pemilik option (misal: `sipepi`) |
| `type` | `option` atau `service` |
| `level` | `1` = cluster, `2` = option item |
| `level_label` | `cluster` untuk level 1, `option` untuk level 2 |
| `parent_id` | `0` untuk cluster, `id cluster` untuk option item |
| `privilege` | Role minimum yang bisa mengisi nilai: `guest`, `member`, `admin`, dll |
| `status` | `on` atau `off` — hanya yang `ON` tampil di menu Pengaturan |
| `value` | Nilai aktual yang disimpan oleh admin |

### Contoh Data

```sql
-- Cluster
INSERT INTO options (app, type, level, level_label, privilege, parent_id, nama, keterangan, status)
VALUES ('sipepi', 'option', 1, 'cluster', 'member', 0, 'Tahun dan Bulan', 'Setting tahun dan bulan', 'on');
-- Misalnya id = 1

-- Option items (level 2, type = input type: text/textbox/radio/checkbox)
INSERT INTO options (app, type, level, level_label, privilege, parent_id, nama, status)
VALUES ('sipepi', 'text', 2, 'option', 'guest', 1, 'Tahun', 'on');

INSERT INTO options (app, type, level, level_label, privilege, parent_id, nama, status)
VALUES ('sipepi', 'text', 2, 'option', 'guest', 1, 'Bulan', 'on');
```

> **Catatan:** Kolom `modify_at` dan `modify_by` harus di-unset sebelum INSERT karena kolom datetime tidak boleh diisi string kosong. Framework menangani ini otomatis di controller `option.php`.

## Routing

### Route Portal (core/config/route.xml)

```xml
<route>
    <method>GET</method>
    <uri>/{app}/options</uri>
    <handler>Gov2lib\optionsHandler</handler>
</route>
<route>
    <method>GET</method>
    <uri>/{app}/options/{role}</uri>
    <handler>Gov2lib\optionsHandler</handler>
</route>
<route>
    <method>GET</method>
    <uri>/{app}/services</uri>
    <handler>Gov2lib\optionsHandler</handler>
</route>
<route>
    <method>GET</method>
    <uri>/{app}/services/{role}</uri>
    <handler>Gov2lib\optionsHandler</handler>
</route>
```

### Route gov2option (apps/gov2option/xml/route.xml)

```xml
<!-- API getList -->
<route>
    <method>GET</method>
    <uri>/gov2option/index/{cmd}[/{id}]</uri>
    <handler>gov2option\model\index</handler>
</route>

<!-- Setup & View (dengan pageID) -->
<route>
    <method>GET</method>
    <uri>/gov2option/{pageID}/{privilege}</uri>
    <handler>gov2option\model\option</handler>
</route>
<route>
    <method>GET</method>
    <uri>/gov2option/{pageID}/{privilege}/{cmd}[/{id}]</uri>
    <handler>gov2option\model\option</handler>
</route>
<route>
    <method>POST</method>
    <uri>/gov2option/{pageID}/{privilege}</uri>
    <handler>gov2option\model\option</handler>
</route>
```

## Konfigurasi App gov2option

### dsnSource

gov2option menggunakan DB yang sama dengan app utama. Buat file `dsnSource.{stage}.xml` untuk setiap environment:

```
apps/gov2option/xml/dsnSource.local.xml
apps/gov2option/xml/dsnSource.dev.xml
apps/gov2option/xml/dsnSource.prod.xml
```

Format file sama dengan dsnSource app lain (lihat [06-Database](06-Database)).

> **Penting untuk server ayam:** buat `dsnSource.dev.xml` dengan entry `<name>ayam.gov2.web.id</name>`.

### dbTables.xml

Tabel `options` sudah terdaftar di `apps/gov2option/xml/dbTables.xml` sehingga bisa diakses melalui `$this->tbl->options`.

## Menambahkan Options ke Aplikasi Baru

### Langkah-langkah

1. **Buat cluster dan option items** via `/{pageID}/options/setup`

2. **Pastikan dsnSource gov2option** mencakup server yang digunakan

3. **Options otomatis muncul** di offcanvas Pengaturan karena `getList` query global

4. **Baca nilai dari aplikasi:**

```php
use Gov2lib\gov2option;

// Inisialisasi
$gov2option = new gov2option();

// Baca satu nilai
$tahun = $gov2option->get('Tahun');
```

### Tidak Perlu Konfigurasi Tambahan

Selama tabel `options` ada dan ada entri dengan `app='{pageID}'` dan `status='on'`, app tersebut otomatis muncul di panel Pengaturan sidebar.

## Auth & Privilege

| Aksi | Role Minimum |
|------|-------------|
| Lihat menu Pengaturan di sidebar | Login (account_id ada di session) |
| Buka offcanvas & daftar app | `guest` (getList tidak cek auth ketat) |
| Setup option definitions | `webmaster` |
| Isi nilai options (view) | `webmaster` (default di `options.php`) |

> Auth dihandle oleh `Gov2lib\options` constructor: `$self->ses->authenticate("webmaster")`.

## Arah Pengembangan

### Semua Konfigurasi Aplikasi via Options

Tujuan ke depan: **semua ketentuan awal per-aplikasi disimpan di tabel `options`** melalui mekanisme ini, tidak ada nilai yang di-hardcode di dalam kode PHP. Setiap app yang butuh konfigurasi cukup mendaftarkan cluster + item di setup page, dan membaca nilainya via `Gov2lib\gov2option`.

### XML-based Setup (Tanpa Database) — ✅ Terimplementasi v5.0.3

Sejak **v5.0.3**, `gov2option` mendukung **XML sebagai fallback penyimpanan options**, sehingga phpVB bisa dijalankan tanpa database sama sekali (tier statis — lihat [release notes v5.0.3](release-notes/v5.0.3)).

Format file:

```xml
<!-- apps/{app}/xml/options.xml -->
<options>
  <cluster name="Tahun dan Bulan" type="option" privilege="guest">
    <item name="Tahun" type="text" value="2026"/>
    <item name="Bulan" type="text" value="07"/>
  </cluster>
</options>
```

Mapping ke bentuk rows tabel `options`: cluster = row level 1 (`level_label` `cluster`), item = row level 2 dengan `parent_id` menunjuk cluster-nya; `id` sintetis berurutan sesuai dokumen; item mewarisi `privilege` cluster dan bisa override per-item. Default atribut: `type` cluster `option` / item `text`, `status` `on`.

**Keputusan arsitektur v5.0.3 (di-superseded rantai 4 sumber #6134 — lihat bagian [Rantai Resolusi Nilai](#rantai-resolusi-nilai--4-sumber)):**

| Aspek | Keputusan |
|-------|-----------|
| Priority | ~~**DB menang** — XML hanya dibaca saat koneksi DB tidak tersedia~~ **Superseded**: kini `pinned JSON > DB > REST > XML` — XML jadi preseden *terakhir* (jaminan boot ter-konfigurasi); tanpa pinned, perilaku tetap DB > XML |
| Peran XML | Definisi statis read-only bawaan app (factory default) — bukan seed/override; tetap ditulis manusia, tidak pernah ditulis runtime |
| `gov2option->get()` / `getAll()` | Fallback ke `apps/{app}/xml/options.xml` saat DB gagal; semantik filter meniru WHERE (and/or, **case-insensitive** seperti collation `*_ci` MySQL) |
| App tanpa DSN **dan** tanpa options.xml | `get()` → `null`, `getAll()` → `[]` — **tanpa halaman error** (sebelumnya semua route error `NoDSNConfigFile`) |
| App driver `supabase` (tier 3, v5.0.6) | Options dari **pinned JSON > REST gajah > XML**: jalur SQL/DBConnector tidak disentuh sama sekali — sediakan `options.xml` (boleh kosong `<options/>`); REST gagal/kosong dan tanpa file → null/`[]` silent. Lihat [21-Data-Tiers](21-Data-Tiers) |

Masih arah pengembangan (belum diimplementasi): `getList` API scan `apps/*/xml/options.xml`, integrasi setup page (edit nilai XML), dan penulisan options ke XML.

## File Referensi

| File | Deskripsi |
|------|-----------|
| `core/config/route.xml` | Route portal `/{app}/options/{role}` |
| `core/lib/optionsHandler.php` | Handler inisialisasi |
| `core/lib/options.php` | Controller: setup/view/view_services |
| `core/template/general/option_setup.html` | Template iframe setup |
| `core/template/general/option_view.html` | Template iframe view |
| `core/template/cube/cubeSideNav.html` | Sidebar item Pengaturan |
| `core/template/cube/cubeLayout.html` | Offcanvas panel + Vue component registration |
| `apps/gov2option/index.php` | Controller: getList API |
| `apps/gov2option/model/index.php` | Model: query getList |
| `apps/gov2option/option.php` | Controller: CRUD + save values |
| `apps/gov2option/model/option.php` | Model: getOptions, saveItems, doBrowse |
| `apps/gov2option/vue/cube-menu-settings.vue` | Vue component offcanvas |
| `apps/gov2option/vue/gov2option.vue` | Vue component form view |
| `apps/gov2option/sql/options_table.sql` | DDL tabel options |
| `apps/gov2option/json/option.json` | Field schema form setup |

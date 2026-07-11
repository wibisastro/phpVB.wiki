# Data Tiers — Deklarasi Datasource per App

phpVB mendukung **3 tier datasource** yang dipilih **per-app** murni lewat konfigurasi — sejak v2.0.6 (fase T4, Redmine gov2 #6085) ganti tier **tidak butuh perubahan kode model sama sekali**.

## Ringkasan Tier

| Tier | Sumber data | Deklarasi | Contoh app di repo |
|------|-------------|-----------|--------------------|
| **1 — Statis** | File lokal (json/xml/md/txt/csv/kml/sql) via `Gov2lib\fileSource` + `options.xml` | **Tanpa** file `dsnSource.{stage}.xml` | `apps/home` (viewer: `/home/viewer/{format}/{file}`) |
| **2 — MySQL** | CRUD via MeekroDB (`MeekroAdapter`) | Entri DSN **tanpa** tag `<driver>` atau `<driver>meekro</driver>` | `apps/home` (`crud.php`) dan seluruh 633 portal produksi |
| **3 — Supabase** | CRUD via REST PostgREST (`SupabaseAdapter`), tanpa koneksi DB langsung | Entri DSN `<driver>supabase</driver>` | `apps/gov2gajah` (dulu `gov2pilot`) |

Backward compatible: semua DSN existing tanpa tag `<driver>` tetap meekro; app tanpa DSN tetap render normal (options dari XML atau kosong silent).

## Deklarasi Tier

Tier ditentukan oleh `apps/{app}/xml/dsnSource.{stage}.xml`:

```xml
<!-- Tier 2 — MySQL (default, tag driver boleh dihilangkan) -->
<list>
  <dsn>
    <name>master</name>
    <driver>meekro</driver>
    <user>...</user><pass>...</pass>
    <host>...</host><port>3306</port><db>...</db>
  </dsn>
</list>
```

```xml
<!-- Tier 3 — Supabase/PostgREST -->
<list>
  <dsn>
    <name>master</name>
    <driver>supabase</driver>
    <url>https://gajah.gov3.id</url>
    <key>eyJ...</key>            <!-- anon = read-only; service_role = tulis penuh -->
    <schema>public</schema>      <!-- opsional, default public -->
  </dsn>
</list>
```

Tier 1: hapus/tiadakan file DSN — selesai.

**Penting — nama entri DSN yang diminta portal = `SERVER_NAME`** (`core/config/index.php` men-set `$config->domain->attr['dsn'] = $serverName`). Untuk smoke lokal via `php -S localhost:...` (jalankan dari `public/`, host `localhost` agar STAGE=`local`) entri harus bernama `<name>localhost</name>`. File `dsn*.xml` gitignored — kredensial tidak pernah masuk repo.

## Cara Kerja: db(), repo(), dan Driver-Branch crudModel

`dsnSource` menyediakan dua seam (lazy, cache per DSN — ganti DSN via `credentialDB()` mem-flush cache):

- **`$this->db(): DatabaseInterface`** — adapter sesuai driver: `MeekroAdapter` (SQL penuh) atau `SupabaseAdapter` (REST; raw query/transaksi melempar `UnsupportedDriverOperationException`).
- **`$this->repo(): CrudRepositoryInterface`** — kontrak row-level **wajib lintas-tier** (add/read/update/delete/browse/count/columns). Kode app baru dianjurkan bicara ke sini.

Method CRUD `crudModel` **driver-branch** (T4): pada driver supabase, `doRead` / `doBrowse` / `doCountChildren` / `doDel` / `updateChildren` / `setBreadcrumb` berjalan lewat `repo()` (REST); pada meekro semua SQL existing dijalankan **byte-identik** (zero risiko regresi untuk 36 model × 633 portal). `doAdd`/`doUpdate` sudah lintas-driver via `db()` (columnList + insert + update `id=%i` terpetakan penuh ke PostgREST).

Bukti "ganti driver saja": model `apps/gov2gajah/model/index.php` tidak meng-override satu pun method CRUD, dan suite integrasi yang sama (`tests/Integration/CrudModelParityBase.php`) lulus di MySQL (`CrudModelMySQLTest`) maupun gajah (`CrudModelGajahTest`).

## Operasi yang Meekro-Only (Deliberate)

Operasi join-heavy **belum** terpetakan ke PostgREST dan di driver supabase melempar `UnsupportedDriverOperationException` dengan pesan yang jelas:

- `crudModel::doTagging` — insert relasi + baca lintas tabel
- `crudModel::doBrowseTags` — SELECT dengan alias kolom
- `crudModel::resolveWilayahHierarchy` — JOIN antar-level wilayah

Bila dibutuhkan di tier 3, sediakan **RPC atau view** di Supabase lalu petakan — keputusan menyusul kalau ada kebutuhan nyata.

## RLS: anon vs service_role

Key di DSN menentukan hak tulis (dicontohkan tabel pilot `public.phpvb_gajah_todo` dan `public.phpvb_gajah_wilayah`, policy `anon_read_only`):

| Key | Baca | Tulis |
|-----|------|-------|
| `anon` | ✅ (policy SELECT) | ❌ — PostgREST balas 42501, tampil bersih sebagai notifikasi error |
| `service_role` | ✅ | ✅ (bypass RLS) |

Deploy dev/prod: isi service key di DSN server (file gitignored). Catatan gateway: Kong gajah memvalidasi `apikey` sebagai **string statis** terdaftar — token harus byte-identik dengan key instance, bukan sekadar JWT valid.

## Pinggiran Tier (T4)

- **MeekroDB lazy** — `db.class.php` hanya di-require dari jalur meekro (`credentialDB`, `MeekroAdapter`, `DBConnector`, sesi login). Tier 1 & 3 tidak menyeret MeekroDB → bisa jalan di PHP **tanpa ekstensi mysqli**.
- **Options** — app tier 3 (dan tier 1) membaca options **hanya** dari `apps/{app}/xml/options.xml` (boleh kosong `<options/>`); tanpa file itu `get()` → `null` / `getAll()` → `[]` silent. Lihat [12-Options](12-Options).
- **Session** — `gov2session` (login, member, privilege) **selalu MySQL master**; session store tidak ikut tier per-app. App tier 3 murni-publik tidak menyentuhnya.
- **dbTables.xml** — tetap dipakai semua tier ber-DB untuk nama tabel; opsional untuk tier 1 (v2.0.3).

## Referensi Kode

| File | Peran |
|------|-------|
| `core/lib/dsnSource.php` | Parse `<driver>`, `db()`/`repo()`, `requireMeekroDB()` |
| `core/lib/crudModel.php` | Driver-branch CRUD + guard join-heavy |
| `core/lib/Database/MeekroAdapter.php` · `MeekroCrudRepository.php` | Tier 2 |
| `core/lib/Database/SupabaseAdapter.php` · `SupabaseCrudRepository.php` | Tier 3 (mapping REST, error 4xx/5xx → `SupabaseException`) |
| `core/lib/Contracts/CrudRepositoryInterface.php` | Kontrak wajib lintas-tier |
| `core/lib/fileSource.php` | Tier 1 |
| `apps/gov2gajah/` | Contoh app tier 3 end-to-end |
| `tests/Integration/CrudModelParityBase.php` | Suite parity lintas-driver |

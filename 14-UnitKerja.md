# Fitur Unit Kerja

Dokumentasi fitur **Unit Kerja** pada phpVB Framework — komponen pemilihan unit organisasi yang tersedia di side panel header.

## Mengapa Unit Kerja?

Aplikasi yang melayani banyak unit organisasi membutuhkan mekanisme bagi pengguna untuk memilih konteks unit kerja aktif. Setelah memilih, seluruh operasi (query data, laporan, input) akan mengacu pada unit tersebut. Fitur ini bersifat generik — isinya bisa berupa kementerian, dinas, perusahaan, atau struktur organisasi lain sesuai kebutuhan.

## Arsitektur

### Side Panel

Unit Kerja ditampilkan dalam **side panel offcanvas** yang juga menampung komponen lain (Pengaturan, dan komponen masa depan). Side panel menggunakan mekanisme DOM toggle — setiap view (`unitkerja`, `pengaturan`, dll.) adalah `<div>` terpisah yang di-toggle via `display:none`.

```
cubeLayout.html
└── #sidePanelOffcanvas (Bootstrap Offcanvas)
    ├── #sidePanel-unitkerja   → <cube-unitkerja>
    └── #sidePanel-pengaturan  → <cube-menu-settings>
```

Side panel dibuka melalui fungsi global:

```javascript
window.openSidePanel('unitkerja');   // dari topbar indicator
window.openSidePanel('pengaturan'); // dari sidebar / dropdown
```

### Topbar Indicator

Di header (cubeHeader.html), terdapat indikator unit kerja yang menampilkan nama unit aktif atau teks "Pilih Unit Kerja". Klik indikator ini membuka side panel unit kerja.

```html
<a href="#" onclick="event.preventDefault(); openSidePanel('unitkerja')">
  <i class="bi bi-building"></i> {{ _SESSION['unit_nama'] }}
</a>
```

## Komponen Vue: cube-unitkerja

File: `apps/gov2option/vue/cube-unitkerja.vue`

### Fitur

| Fitur | Deskripsi |
|-------|-----------|
| Tree drilldown | Navigasi hierarki organisasi secara lazy-load per level |
| Breadcrumb | Navigasi balik ke level sebelumnya |
| Search | Pencarian dengan debounce 300ms |
| Lock by role | Role `member` atau tanpa role → unit kerja dikunci (tidak bisa diubah) |
| Error alert | Jika API gagal (misal tabel belum ada), tampilkan alert di dalam panel |
| Topbar update | Setelah memilih unit, indikator di topbar diupdate via DOM manipulation |

### Data Flow

```
1. created()     → loadConfig() + loadTree(0)
2. User klik     → drillDown(item) / selectUnit(item) / resetUnit()
3. selectUnit()  → API changePortal → update session + topbar
4. resetUnit()   → API resetPortal  → clear session + topbar
```

## API Endpoints

Semua endpoint berada di model `gov2option\model\index`. Route: `GET /gov2option/index/{cmd}[/{id}]`.

| Method | Endpoint | Deskripsi |
|--------|----------|-----------|
| GET | `/gov2option/index/getUnitKerjaConfig` | Baca konfigurasi dari session (role, locked, unit_nama, unit_id) |
| GET | `/gov2option/index/getUnitKerjaList[/{id}]` | Data tree — tanpa id = root (parent_id=0), dengan id = children |
| GET | `/gov2option/index/searchUnitKerja?q=...` | Cari unit berdasarkan nama atau kode (LIKE, max 50 hasil) |
| GET | `/gov2option/index/changePortal/{id}?portal=...&nama=...` | Simpan pilihan unit ke session |
| GET | `/gov2option/index/resetPortal` | Hapus pilihan unit dari session |

### Response Format

Semua endpoint mengembalikan data via `$doc->responseGet()`:
- **Sukses**: HTTP 200, body = data array
- **Error**: HTTP 422, body = `{ class: 'is-danger', notification: '...', callback: 'openErr' }`

## Database

### Tabel Organisasi

Saat ini menggunakan tabel `kementerian` (akan di-rename ke `organisasi` di refactor berikutnya).

Konfigurasi di `apps/gov2option/xml/dbTables.xml`:
```xml
<table name="kementerian">kementerian</table>
```

DDL: `apps/gov2option/sql/kementerian.sql`

### Skema Tabel

| Kolom | Tipe | Deskripsi |
|-------|------|-----------|
| id | INT | Primary key, auto increment |
| parent_id | INT | Referensi ke parent (0 = root) |
| level | INT | Level dalam hierarki |
| kode | VARCHAR | Kode unit (misal "010", "010.01") |
| nama | VARCHAR | Nama unit organisasi |
| portal | VARCHAR | Identifier portal |
| active | TINYINT | Status aktif |

### Deteksi Hierarki

Setiap item di tree dicek apakah punya children:
```php
$qc = "SELECT COUNT(*) FROM {$this->tbl->kementerian} WHERE parent_id=%i";
$result[$i]['has_children'] = (int)$cnt > 0;
```

## Session

Saat user memilih unit kerja, data disimpan ke JWT session:

| Key | Deskripsi |
|-----|-----------|
| `opd_id` | ID unit terpilih |
| `opd` | Portal unit |
| `portal_nama` | Nama unit (alias) |
| `unit_nama` | Nama unit |
| `unit_id` | ID unit (alias) |
| `change_portal` | Flag bahwa portal sudah diubah |

## Error Handling

Jika API mengembalikan error (HTTP 422), komponen menampilkan **Bootstrap alert-danger** di dalam panel unit kerja. Pesan diambil dari `response.data.notification`. Alert bisa di-dismiss dengan tombol close.

Contoh kasus: tabel `kementerian` belum di-import di server → query gagal → exceptionHandler → responseGet return 422 → alert muncul di panel.

## TODO Refactor

- [ ] Rename tabel `kementerian` → `organisasi`
- [ ] Update dbTables.xml dan SQL DDL
- [ ] Pertimbangkan kolom tambahan (tipe organisasi, dsb)

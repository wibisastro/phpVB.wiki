# 15. Pageroles — Sistem Kontrol Akses Halaman

## Tujuan

`pageroles.xml` adalah mekanisme **access control** di phpVB yang menentukan level privilege minimum untuk mengakses suatu halaman atau fitur. Setiap app dapat mendefinisikan pemetaan role-ke-level sendiri, sehingga app yang berbeda bisa punya kebijakan akses yang berbeda pula.

**Contoh:** App `gov2login` menetapkan `member=3` (ketat — hanya admin ke atas), sementara `components` menetapkan `member=2` (semua member bisa akses).

## Cara Kerja

### Alur Autentikasi

```
authenticate('privilege')
  → handleAuthorization()
    → readXML(pageID, "pageroles")          // cari app-specific
    → fallback ke config.{STAGE}.xml        // kalau tidak ada
    → getRoleLevel('member', 'role')         // ambil level user dari ENUM
    → compare: userLevel >= requiredLevel?   // akses diberikan atau ditolak
```

### Prioritas Loading

1. **App-specific:** `apps/{pageID}/xml/pageroles.xml` — diutamakan jika ada
2. **Global fallback:** `core/config/config.{STAGE}.xml` → elemen `<pageroles>`

### Kode Inti (`gov2session.php`)

```php
private function handleAuthorization(string $pageID, object $doc, object $config, string $_privilege): void
{
    $_userRole = $this->getRoleLevel('member', 'role');
    $_customPageroles = $this->readXML($pageID, "pageroles");
    $_pageRole = $_customPageroles ? (array)$_customPageroles : (array)$config->pageroles;

    if ($_userRole[$this->val['userRole']] < $_pageRole[$_privilege]) {
        throw new \Exception("Unauthorized:...");
    }
}
```

## Format File

```xml
<?xml version="1.0" encoding="UTF-8"?>
<pageroles>
    <guest>1</guest>
    <member>2</member>
    <admin>3</admin>
    <webmaster>4</webmaster>
</pageroles>
```

Setiap elemen XML memetakan **nama privilege** ke **level numerik**. Saat `authenticate('guest')` dipanggil, sistem membandingkan level role user dengan angka di elemen `<guest>`.

### Elemen Khusus

| Elemen | Fungsi |
|--------|--------|
| `<default>` | Level untuk privilege yang tidak didefinisikan (biasanya `0`) |
| `<closed>` | Menutup akses — menampilkan pesan "Menu ini ditutup" |
| `<developer>` | Level tertinggi, hanya di config global |

## Daftar pageroles.xml per App

| App | guest | member | admin | webmaster | Khusus |
|-----|-------|--------|-------|-----------|--------|
| **components** | 1 | 2 | 3 | 4 | — |
| **gov2pipe** | 1 | 2 | 3 | 4 | closed=5 |
| **gov2login** | 1 | 3 | 4 | 5 | default=0 |
| **gov2survey** | 1 | 3 | 4 | 5 | default=0 |
| **config.dev.xml** | 1 | 2 | 3 | 4 | closed=5, developer=6 |
| **config.local.xml** | 1 | 2 | 3 | 4 | closed=5, developer=6 |

### Perbedaan Penting

- `gov2login` dan `gov2survey` menetapkan `member=3` — artinya user dengan role `member` (level 2) **tidak bisa** akses privilege `member`. Hanya `admin` (level 3) ke atas yang bisa.
- `components` dan `gov2pipe` menetapkan `member=2` — user `member` cukup untuk akses.

## Hubungan dengan UserRole Enum

Level di pageroles.xml **bukan** level di `UserRole` enum. Keduanya adalah angka berbeda:

| UserRole Enum | Level Enum | Keterangan |
|---------------|------------|------------|
| public | 0 | Tanpa login |
| guest | 1 | Sudah login, belum disetujui |
| member | 2 | Anggota biasa |
| admin | 3 | Administrator |
| webmaster | 4 | Pengelola sistem |
| owner | 5 | Pemilik |

Level di pageroles.xml mengacu ke urutan ENUM kolom `role` di tabel `member` (dimulai dari 1), **bukan** ke `UserRole::level()`. Ini adalah desain legacy yang perlu diperhatikan.

## API Endpoint

Gov2option menyediakan endpoint untuk membaca pageroles dari frontend:

```
GET /gov2option/index/getPageroles/{appID}
```

Response: JSON object `{ "guest": "1", "member": "2", ... }`

Digunakan oleh offcanvas Pengaturan (`cube-menu-settings.vue`) untuk menampilkan daftar role yang tersedia di accordion Role.

## Gotcha & Tips

1. **`authenticate('member')` bukan untuk semua member** — Tergantung nilai `<member>` di pageroles.xml app tersebut. Di `gov2login`, `member=3` berarti hanya admin+. Gunakan `authenticate('guest')` jika cukup login saja.

2. **App tanpa pageroles.xml** — Otomatis pakai config global (`config.{STAGE}.xml`). Ini aman karena config global punya mapping lengkap.

3. **Menambah app baru** — Copy `apps/components/xml/pageroles.xml` sebagai template standar (guest=1, member=2, admin=3, webmaster=4).

4. **`authenticate('public')` tidak hit DB** — Level public=0 selalu lolos tanpa cek member table.

## Lihat Juga

- [07-Authentication.md](07-Authentication) — Alur autentikasi lengkap
- [14-Options.md](12-Options) — Sistem options & services
- `core/lib/Enums/UserRole.php` — Enum role dan level
- `core/lib/gov2session.php` — Implementasi `handleAuthorization()`

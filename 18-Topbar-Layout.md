# Topbar Layout

Dokumentasi layout topbar (header bar) pada Cube theme. File sumber: `core/template/cube/cubeHeader.html`.

## Visual Layout

### Desktop (≥992px, logged in)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  ≡  ⊞  │  🔔³  │  🏠  │  Breadcrumb / Nav Path   │  🏢 Nama Instansi │ Nama [A] ▾ │
│  (1)    │  (2)  │  (4) │  (5)                     │  (6)              │  (7)       │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Mobile (<992px, logged in)

```
┌──────────────────────────────────────────────┐
│  ≡  ⊞  │  🔔³  │  [LOGO]  │  🏢  │  [A] ▾  │
│  (1)    │  (2)  │  (3)     │  (6) │  (7)    │
└──────────────────────────────────────────────┘
```

### Guest (belum login)

```
┌──────────────────────────────────────────────────────────────────┐
│  ≡  ⊞  │  🏠  │  Breadcrumb       │  [Signup]  [Login]         │
│  (1)    │  (4) │  (5)              │  (7a)                      │
└──────────────────────────────────────────────────────────────────┘
```

## Daftar Komponen

### (1) Sidebar Toggle

| | |
|---|---|
| **Icon** | `bi-list` (hamburger) + `bi-layout-sidebar` (pin) |
| **Visibility** | Selalu tampil |
| **File** | `cubeHeader.html` baris 1–9 |
| **Fungsi** | Toggle sidebar (expand/collapse) dan pin sidebar (tetap terbuka) |

### (2) Notifikasi

| | |
|---|---|
| **Icon** | `bi-bell` dengan badge angka (`bg-danger`) |
| **Visibility** | Login only (`_SESSION['account_id']`) |
| **File** | `cubeHeader.html` baris 12–21 |
| **Fungsi** | Placeholder notifikasi (dummy, belum ada backend) |
| **Badge** | `position-absolute`, `top:2px; right:2px` — nempel di pojok kanan atas icon |
| **Responsif** | Selalu tampil (desktop & mobile) |

### (3) App Brand SM (Logo Mobile)

| | |
|---|---|
| **Element** | `<img>` logo |
| **Visibility** | `d-lg-none` — hanya tampil di mobile |
| **File** | `cubeHeader.html` baris 23–29 |
| **Fungsi** | Menampilkan logo aplikasi di layar kecil sebagai pengganti breadcrumb |

### (4) Home Button

| | |
|---|---|
| **Icon** | `bi-house` |
| **Visibility** | `d-none d-lg-flex` — hanya tampil di desktop |
| **File** | `cubeHeader.html` baris 31–35 |
| **Fungsi** | Link ke `/` (halaman utama) |
| **Style** | Warna `#5b4fb9` (primary Cube), background putih |

### (5) Breadcrumb

| | |
|---|---|
| **Element** | Vue component `<gov2navbreadcrumb>` |
| **Visibility** | `d-none d-lg-flex` — hanya tampil di desktop |
| **File** | `cubeHeader.html` baris 37–41 |
| **Data source** | `/components/gov2nav/breadcrumb/{pageID}/{className}` |

### (6) Instansi Indicator

| | |
|---|---|
| **Icon** | `bi-building` + teks nama instansi |
| **ID** | `topbarUnitKerja` |
| **Visibility** | Login only. Teks: `d-none d-lg-inline` (desktop only), icon: selalu tampil |
| **File** | `cubeHeader.html` baris 49–64 |
| **Fungsi** | Klik → `openSidePanel('instansi')` → buka offcanvas instansi |
| **Tooltip** | Cube tooltip (`data-bs-toggle="tooltip"`) — nama lengkap instansi saat hover |
| **Teks truncate** | `max-width:200px` dengan `text-truncate` |
| **Update dinamis** | `updateTopbar()` di `cube-instansi.vue` — update innerHTML + `data-bs-title` + re-init tooltip |

### (7) User Dropdown

| | |
|---|---|
| **Element** | Bootstrap dropdown (`data-bs-toggle="dropdown"`) |
| **ID** | `userSettings` |
| **Visibility** | Login only. Nama: `d-lg-block d-none` (desktop only), avatar: selalu tampil |
| **File** | `cubeHeader.html` baris 68–100 |
| **Avatar** | Huruf pertama fullname, `bg-primary-subtle text-primary` |
| **Dropdown items** | Profile (link + role), Pengaturan (`openSidePanel`), Logout (btn-danger) |

### (7a) Signup / Login Buttons

| | |
|---|---|
| **Visibility** | Guest only (tidak login, menggantikan user dropdown) |
| **File** | `cubeHeader.html` baris 91–97 |
| **Style** | Signup: `btn-outline-primary`, Login: `btn-primary` |
| **Login URL** | `/{pageID}/login?type=gov2` |

## Container Structure

```
<header>
  ├── div.d-flex                          ← (1) Sidebar Toggle
  ├── a (notifikasi)                      ← (2) Notifikasi [login only]
  ├── div.app-brand-sm                    ← (3) Logo Mobile [mobile only]
  ├── a (home)                            ← (4) Home [desktop only]
  ├── div (breadcrumb)                    ← (5) Breadcrumb [desktop only]
  └── div.header-actions                  ← wrapper kanan
      └── div.header-actions-container.rounded-4
          ├── a#topbarUnitKerja           ← (6) Instansi [login only]
          └── div.dropdown                ← (7) User / (7a) Guest buttons
</header>
```

## Responsivitas (Breakpoint)

Breakpoint utama: **`lg` = 992px** (Bootstrap 5).

| Komponen | Desktop (≥992px) | Mobile (<992px) |
|----------|-----------------|-----------------|
| Sidebar Toggle | Tampil | Tampil |
| Notifikasi | Tampil | Tampil |
| App Brand SM | Hidden | Tampil (logo) |
| Home | Tampil (icon) | Hidden |
| Breadcrumb | Tampil | Hidden |
| Instansi | Icon + teks | Icon only |
| User | Avatar + nama | Avatar only |

## Side Panel

Topbar memicu dua side panel (offcanvas) yang didefinisikan di `cubeLayout.html`:

| Trigger | Panel | Vue Component |
|---------|-------|---------------|
| Klik instansi indicator | `openSidePanel('instansi')` | `cube-instansi.vue` |
| Klik "Pengaturan" di user dropdown | `openSidePanel('pengaturan')` | `cube-menu-settings.vue` |

Mekanisme: pure DOM toggle (`display:none`) per panel view, bukan Vue reactivity. Lihat [Side Panel & Instansi](16-UnitKerja) untuk detail.

## File Terkait

| File | Keterangan |
|------|------------|
| `core/template/cube/cubeHeader.html` | Template topbar (Twig) |
| `core/template/cube/cubeLayout.html` | Layout utama + side panel + `openSidePanel()` JS |
| `public/cube/js/custom.js` | Cube JS — init tooltip (`data-bs-toggle="tooltip"`) dll |
| `apps/gov2option/vue/cube-instansi.vue` | Vue component instansi (termasuk `updateTopbar()`) |
| `apps/gov2option/vue/cube-menu-settings.vue` | Vue component pengaturan |

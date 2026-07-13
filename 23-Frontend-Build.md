# Frontend Build — Vue 3 + Vite (Dua Jalur)

Sejak **v5.1.1** (Fase 3b, Redmine gov2 #6118) frontend phpVB memakai **Vue 3** dengan dua jalur yang saling melengkapi. Halaman ini menjelaskan arsitektur, cara build, dan kontrak kompatibilitasnya.

> Garis v5.1.x TIDAK untuk fleet portal produksi (fleet tetap garis v5.0.x, eks v2.x). Konsumen: portal dev, app/instansi baru.

## Prinsip: Build Step Tanpa Membebani Developer Daerah

Sesuai Prinsip #6 (deploy = `git pull`, tanpa Node):

- **Vite hanya dijalankan core team/agen.** Output build `public/dist/` **DI-COMMIT** ke repo.
- Developer daerah tidak menulis `.vue` jalur core, tidak menjalankan build.
- Pola multi-vue per-app (file `.vue` di `apps/<app>/vue/`, load runtime per halaman **tanpa build**) — signature DX phpVB — **dipertahankan**.

## Dua Jalur

### 1. Jalur CORE — bundle Vite

```
frontend/
├── package.json         # vue@3.5, mitt, vue3-sfc-loader; dev: vite 8 + plugin-vue
├── vite.config.js       # lib mode, IIFE tunggal, output ../public/dist/
└── src/
    ├── main.js          # entry: window.phpvb, window.eventBus, shim httpVueLoader
    ├── eventBus.js      # mitt + alias $on/$emit/$off/$once
    ├── loader.js        # adaptor vue3-sfc-loader (jalur app)
    ├── bv.js            # 17 wrapper b-* di atas BS5 native
    └── components/      # komponen inti (Vue 3): Gov2Table, Gov2Pagination,
                         # Gov2Notification, Gov2Search, Gov2FormField, Gov2Button,
                         # Gov2Tagging, Gov2Tagged, Gov2Checkbox, Gov2Progress, Gov2Session
```

Output: `public/dist/main.js` (IIFE, ±2 MB / 577 KB gzip — termasuk Vue full build dengan compiler untuk template in-DOM) + `public/dist/style.css`.

Dimuat di `cubeHead.html` / `cubePrintLayout.html`:

```html
<link rel="stylesheet" href="{{ webroot }}/dist/style.css?v=5.1.2" />
<script src="{{ webroot }}/dist/main.js?v=5.1.2"></script>
```

Komponen inti teregistrasi **global** di setiap page app — tidak perlu registrasi per-layout.

### 2. Jalur APP — runtime load `.vue`

File `apps/<app>/vue/*.vue` tetap di-load runtime via **vue3-sfc-loader** (penerus resmi httpVueLoader, author sama — Franck Freiburger; di-bundle ke `dist/main.js`, self-hosted, no CDN).

- Konvensi auto-scan PHP `document.php::component()` **tidak berubah** — file baru cukup ditaruh di `apps/<app>/vue/`, prefix `_` = disabled.
- Shim `window.httpVueLoader(url)` tetap ada → mengembalikan async component.
- Fallback path per-portal (coba `/<app-halaman>/vue/<file>` dulu, baru URL asli) = perilaku default loader — block `customVueLoader` di layout kini kosong.
- Kompat file lama: `module.exports = {...}` auto-transform ke `export default`.

## Cara Build (core team/agen)

```bash
cd frontend
npm install          # sekali saja
npx vite build       # output ke ../public/dist/ (commit hasilnya!)
```

Butuh Node ≥ 20 (di server ayam: nvm, `export PATH=$HOME/.nvm/versions/node/v22.22.0/bin:$PATH`).

Setelah build, **naikkan query `?v=`** di `cubeHead.html`/`cubePrintLayout.html` bila rilis versi baru (cache busting).

## API Global (window.phpvb)

| Properti | Keterangan |
|----------|------------|
| `phpvb.createPageApp(options)` | Mount aplikasi halaman — pengganti `new Vue({el:'#app'})`. Menerima `el`, `components`, `data`, `methods`, `created`, `watch` dll; auto-merge `window.__VUE_DATA__/__VUE_METHODS__/__VUE_CREATED__` |
| `phpvb.Vue` | Namespace Vue 3 penuh (`ref`, `computed`, `defineAsyncComponent`, …) |
| `phpvb.eventBus` | = `window.eventBus` (mitt + alias `$on/$emit/$off/$once`) |
| `phpvb.loadVue(url)` | Async component dari URL `.vue` (dipakai shim `httpVueLoader`) |
| `phpvb.components` | Map komponen inti |
| `phpvb.version` | Versi bundle |

## Data Bridge Legacy (tetap didukung)

`vueData` / `vueComputed` / `vueMethods` / `vueCreated` / `vueWatch` via Twig (`vueJS.html` / `cubeJS.html`) tetap bekerja — di-inject ke dalam options `createPageApp`. Alternatif baru: `window.__VUE_DATA__` dkk. sebelum mount.

## Idiom Vue 2 yang TIDAK Lagi Jalan di File `.vue` Jalur App

| Idiom Vue 2 | Pengganti |
|-------------|-----------|
| `filters: {...}` + pipe `{{ x \| f }}` | method/computed biasa: `{{ f(x) }}` |
| `this.$set(obj, 'k', v)` / `$delete` | assignment langsung: `obj.k = v` (reaktif di Vue 3) |
| `<template slot="nama">` | `<template #nama>` |
| `this.$root.$emit('bv::toggle::collapse', id)` | `eventBus.$emit('bv::toggle::collapse', id)` |
| `this.$bvModal.msgBoxConfirm(...)` | `window.confirm(...)` atau wrapper `b-modal` |
| `v-if` pakai variabel `v-for` di elemen sama | pecah: `<template v-for>` di luar, `v-if` di dalam |
| `new Vue()` sebagai event bus | `window.eventBus` (mitt) |

Wrapper `b-*` yang tersedia dari bundle (BS5 native, bukan bootstrap-vue-next): `b-button`, `b-spinner`, `b-badge`, `b-row`, `b-col`, `b-card`, `b-card-header`, `b-collapse`, `b-dropdown(-item/-divider)`, `b-form-checkbox`, `b-form-select`, `b-form-textarea`, `b-modal`, `b-overlay`, `b-tooltip`.

## v5.1.2 (Fase 3c) — Bebas jQuery & Cleanup Legacy

- **jQuery dihapus total** dari framework: `cube/js/custom.js` (sidebar Cube) dan
  `overlay-scroll/custom-scrollbar.js` ditulis ulang vanilla JS (perilaku 1:1);
  OverlayScrollbars memakai build **vanilla v1.13.0** (vendored, versi sama
  dengan CSS existing).
- File legacy dihapus (0 referensi): `httpVueLoader.js`,
  `bootstrap-vue.min.js` + `.old`, `buefy.js`, `vue.js` (runtime Vue 2),
  `vue-scrollto.js`, `select2.js`, `bootstrap.js` (BS4), seluruh keluarga
  `jquery*`, dan `cubeJQueryJS.html`.
- **Fix loader**: compiler template Vue 3 men-transform asset URL relatif di
  `.vue` (mis. `<img src="../../images/working.gif">`) menjadi import — loader
  kini mengembalikan import asset sebagai URL string (`type: '.asset'` di
  `getFile`/`handleModule`). Tanpa fix ini komponen ber-asset relatif gagal
  dimuat via vue3-sfc-loader.

## Referensi

- [16. Layout Guide](16-Layout-Guide) — urutan asset head + struktur mount
- [08. Components](08-Components) — komponen inti & event kontrak
- [05. Templates](05-Templates) — data bridge Twig ↔ Vue
- [Release notes v5.1.2](v5.1.2) + [v5.1.1](v5.1.1)
- Redmine gov2 #6118 (Fase 3), keputusan desain di deskripsi tiket

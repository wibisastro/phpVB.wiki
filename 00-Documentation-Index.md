# phpVB Framework Documentation

Complete documentation for phpVB (PHP Vue Bulma/Bootstrap) Framework — framework web hybrid untuk aplikasi pemerintahan Indonesia. Arsitektur hybrid: PHP+Twig merender layout server-side, Vue.js merender konten interaktif client-side.

## Getting Started

### [01. Home](Home)
Filosofi hybrid rendering, tujuan framework, fitur utama, dan overview.

### [02. Quick Start](02-Quick-Start)
Installation guide and creating your first application.
- Installation & prerequisites
- Database setup
- Creating first app
- Creating CRUD app
- Common issues

### [03. Architecture](03-Architecture)
Framework architecture and core components.
- Directory structure
- Request lifecycle
- Core components
- Design patterns

## Core Concepts

### [04. MVC Guide](04-MVC-Guide)
Model-View-Controller implementation.
- Models (document, dsnSource, crudModel)
- Controllers (page, AJAX, API)
- Views (Twig templates)
- Database operations
- CRUD patterns

### [05. Templates](05-Templates)
Working with Twig templates.
- Template structure
- Template inheritance
- Twig syntax
- Vue.js integration
- Template patterns

### [06. Database](06-Database)
Database operations with MeekroDB.
- Configuration (DSN, tables)
- MeekroDB usage
- CRUD operations
- Hierarchical data
- Validation
- Best practices

### [07. Authentication](07-Authentication)
Authentication and authorization system.
- Session management (JWT)
- Authentication levels
- Authorization
- Superuser system
- SSO integration
- OAuth2/Keycloak
- Member management
- API authentication

### [08. Components](08-Components)
Reusable UI components.
- Built-in components (7 components)
- Loading components
- gov2nav (Navigation)
- gov2notification (Alerts)
- gov2search (Search)
- gov2table (Data table)
- gov2pagination (Pagination)
- gov2formfield (Form fields)
- gov2button (Buttons)
- Creating custom components
- Component communication

## Setup & Operations

### [09. Troubleshooting](09-Troubleshooting)
Common issues and solutions.
- Installation issues
- Routing issues
- Database issues
- Authentication issues
- Template issues
- Vue.js issues
- Performance issues
- Error logging
- Debug mode
- Getting help

### [10. Setup Guide](10-Setup-Guide)
Panduan instalasi dan konfigurasi environment.
- Windows (Laragon/XAMPP/WAMP)
- Linux Ubuntu (Apache)
- Environment configuration
- Troubleshooting setup

### [11. Release Notes](11-Release-Notes)
Catatan perubahan per versi.

## Features

### [12. Options (Pengaturan)](12-Options)
Fitur penyimpanan konfigurasi per-aplikasi.
- Konsep Options & Services
- Hierarki cluster + option item
- Panel Pengaturan di sidebar (offcanvas)
- Setup & View workflow
- Database schema & routing
- Menambahkan Options ke app baru

### [13. Pageroles](13-Pageroles)
Sistem kontrol akses halaman berbasis role.
- Cara kerja & alur autentikasi
- Format pageroles.xml per app
- Prioritas loading (app-specific vs global)
- Perbedaan level antar app
- Hubungan dengan UserRole Enum
- API endpoint getPageroles

### [14. Unit Kerja](14-UnitKerja)
Fitur pemilihan unit organisasi di side panel.
- Side panel offcanvas multi-purpose
- Tree drilldown + search + lock by role
- API endpoints & session management
- Database schema (tabel organisasi)
- Error handling & topbar indicator

### [15. Login, Profile & Logout](15-Login-Profile-Logout)
Routing login/profile/logout yang ditumpangkan pada app aktif.
- Konsep security by obscurity (hidden controllers)
- Alur redirect login ↔ profile
- Route configuration & bagaimana routing bekerja
- Template namespace (@gov2login/ prefix)
- Checklist implementasi

### [16. Layout Guide](16-Layout-Guide)
Dokumentasi lengkap layout Cube theme — semua area, Twig block, dan komponen.
- Head (CSS, JS, fonts), Sidebar (menu, toggle, pin, treeview)
- Header/topbar (visual layout desktop, mobile, guest + semua komponen)
- Content area (notification, pagetitle, content), Footer
- Side panel offcanvas, Vue instance & component registration
- Twig block summary, CSS class reference, script loading order
- Side panel triggers & file terkait

### [21. Data Tiers](21-Data-Tiers)
Deklarasi datasource per app — tier FILE / SQL / REST, driver meekro/supabase (Redmine gov2 #6085, v5.0.3–v5.0.6).
- Deklarasi tier via `dsnSource.{stage}.xml` (`<driver>meekro|supabase</driver>`)
- Format DSN supabase (`<url>/<key>/<schema>`, nama entri = SERVER_NAME)
- Driver-branch crudModel: ganti tier tanpa override model (contoh `apps/gov2gajah`)
- RLS anon vs service_role; operasi join-heavy yang meekro-only
- MeekroDB lazy require (tier 1 & 3 tanpa mysqli), options XML-only, session selalu MySQL master

### [22. Modern Layer](22-Modern-Layer)
HTTP kernel `Gov2lib\Http` ter-wire ke request produksi sejak Fase 2.5 / v5.0.7 (Redmine gov2 #6105).
- Lifecycle request: Request dari superglobals, dispatch via Router (bungkus FastRoute), handler tetap legacy
- ExceptionHandler safety-net (JSON/HTML sesuai Accept); jalur `$doc->exceptionHandler()` legacy tetap jalan
- Response helper untuk kode baru (jalur output legacy belum diganti — alasan parity byte)
- Golden parity harness `tests/golden/golden.sh` (record/verify, 21 kasus)
- Application + Container tersedia, DI menyusul organik

### [23. Frontend Build](23-Frontend-Build)
Vue 3 + Vite dua jalur — bundle inti `dist/` committed vs `.vue` app runtime via vue3-sfc-loader (Redmine gov2 #6118, v5.1.1–v5.1.2).
- Jalur CORE: komponen inti dibundel Vite → `public/dist/` (deploy tetap git pull tanpa Node)
- Jalur APP: `apps/<app>/vue/*.vue` runtime-load, auto-scan PHP tidak berubah
- `phpvb.createPageApp()`, `window.eventBus` (mitt), shim `httpVueLoader`
- Tabel idiom Vue 2 → pengganti Vue 3; wrapper `b-*` BS5 native

### [20. Menu System](20-Menu-System)
Panduan lengkap sistem menu — tiga mode rendering, XML format, sidebar behavior, dan pattern multi-app.
- Overview: gov2nav component, server-side vs client-side rendering
- Tiga mode menu: core default, app override, Vue custom async
- Menu XML format, nested submenu/treeview
- Sidebar toggle/pin dan breadcrumb
- Sidebar array append behavior dan konsekuensi
- Multi-app architecture: core menu, main app aggregates, pattern comparison
- Implementation checklist, contoh lengkap, FAQ

### [17. Error Pages](17-Error-Pages)
Halaman error Cube theme — 404, route not found, dan error handling.
- Jenis error dan template mapping
- error404 (app tidak ada) vs errorRouteNotFound (route salah)
- Flow error handling (exception → template selection)
- README sebagai landing page per app
- Cara membuat error page baru

## Reference

### [18. API Reference](18-API-Reference)
Referensi lengkap class library, built-in apps, konfigurasi, dan dependencies.
- Core Library Classes (Architecture, Contracts, HTTP Layer, Config, Enums, Exceptions)
- Helper Functions
- Legacy & Service & Handler & Utility Classes
- Built-in Applications
- Configuration Files (core & per-app)
- Template Themes
- Dependencies (runtime & development)

### [19. Quick Reference](19-Quick-Reference)
Cheat sheet pola-pola umum — template, database, auth, response, dan perintah server.
- Common Patterns (app, model, controller, route template)
- Database Operations
- Authentication
- Template Variables & Responses
- Command Reference (Composer, MySQL, Apache, permissions)

## Version Information

- **Framework:** phpVB 5.1.2 (garis modern v5.x)
- **PHP Required:** 8.4+
- **Database:** MySQL 5.7+ / MariaDB 10.3+
- **Web Server:** Apache 2.4+ with mod_rewrite
- **Author:** Wibisono Sastrodiwiryo
- **Organization:** eGov Lab UI / Cyber Gov Labs
- **License:** Copyleft (eGov Lab UI)

## Additional Resources

### External Documentation
- [Twig Documentation](https://twig.symfony.com/doc/3.x/)
- [MeekroDB Documentation](https://meekro.com/)
- [FastRoute Documentation](https://github.com/nikic/FastRoute)
- [Vue.js 2 Guide](https://v2.vuejs.org/v2/guide/)
- [Bootstrap 5 Documentation](https://getbootstrap.com/docs/5.3/)

### Community
- **GitHub Repository:** [phpVB on GitHub](#)
- **Issues:** Report bugs and request features
- **Discussions:** Ask questions and share ideas
- **Wiki:** Community-contributed documentation

### Support
- **Documentation:** This wiki
- **Example Apps:** `apps/examples/`
- **Source Code:** Browse framework source for details
- **Error Logs:** Check Apache and PHP error logs

## Contributing

We welcome contributions! Please:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request
5. Follow PSR-4 and framework conventions

## License

phpVB Framework is licensed under Copyleft (eGov Lab UI).

---

**Last Updated:** Juli 2026
**Framework Version:** 5.1.2 (garis modern, non-fleet) / v5.0.x (fleet produksi, eks v2.x)
**Documentation Version:** 5.1

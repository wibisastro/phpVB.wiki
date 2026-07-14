# Release Notes

Catatan perubahan per versi phpVB.

> **Catatan penomoran (final, 12 Jul 2026):** Era phpVB modern memakai garis **v5.x** — lanjutan natural lineage historis (2.x phpFramewerk → 3.0 → 4.0–4.2 → 5.x). Riwayat: dirilis awalnya v5.0.x → 11 Jul di-renumber ke v2.0.x (roadmap v3=frontend/v4=backend) → **12 Jul renumbering DIBATALKAN**, kembali ke v5: **v5.0.x** = Deploy Klasik (v5.0.7 = eks v2.5.0 gate Fase 2.5), **v5.1.x** = Frontend (eks v3.0.x), **v5.2.x** = Backend (rencana, eks v4.x). Tag lama v2.*/v3.0.* dihapus dari kedua remote; tag v5.* menunjuk commit yang sama. Penyebutan nomor lama di commit/journal bersejarah tidak diubah (immutable).

## Garis v5.1.x — Frontend Modernisasi (2026)

> Garis v5.1.x TIDAK untuk fleet portal produksi (fleet tetap garis v5.0.x, eks v2.x). Konsumen: portal dev, app/instansi baru. Redmine gov2 #6118.

- [v5.1.2 — Fase 3c: Cleanup Legacy JS, jQuery Dihapus Total](v5.1.2) — Fase 3 SELESAI
- [v5.1.1 — Fase 3b: Vue 3 + Vite, Komponen Inti di Bundle](v5.1.1) — lihat juga [Frontend Build](23-Frontend-Build)
- [v5.1.0 — Fase 3a: BS5 Final, Template Cube Satu-satunya Default](v5.1.0)

## Garis v5.0.x — Deploy Klasik (2026)

- v5.0.7 — Fase 2.5: Wiring Layer Modern ke Request Produksi (#6105) — lihat [Modern Layer](22-Modern-Layer)
- v5.0.6 — Seleksi Tier via Config (T4 #6085: driver-branch crudModel, rename contoh app `gov2gajah`, MeekroDB lazy)
- [v5.0.5 — SupabaseAdapter / Tier 3](v5.0.5)
- [v5.0.4 — Security Fixes + MeekroAdapter (T2)](v5.0.4)
- [v5.0.3 — Tier Statis](v5.0.3)
- [v5.0.2 — Perbaikan Arsitektur](v5.0.2)
- [v5.0.1 — PHP 8.4 Foundation](v5.0.1)

## Versi Sebelumnya

- [v4.1 - v4.2](v4.1-4.2)
- [v4.0](v4.0)
- [v3.0](v3.0)
- [v2.x](v2.x)
- [v0.1.0](v0.1.0)

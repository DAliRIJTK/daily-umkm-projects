# Daily UMKM Projects

Katalog proyek harian untuk solusi praktis UMKM Indonesia — dikerjakan dengan rotasi **Data Engineering → Web Development → Mobile Engineering**, dilengkapi desain sistem/diagram di Figma & FigJam serta pengujian otomatis.

## Daftar Proyek

| Tanggal | Track | Proyek | Solusi UMKM | Desain Figma / FigJam | Status Tes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-11-24 | Data Engineering | [umkm-kas-margin-etl](https://github.com/DAliRIJTK/umkm-kas-margin-etl) | Normalisasi ekspor transaksi kotor, karantina anomali, rekonsiliasi Tunai/QRIS/Transfer, & hitung margin harian per SKU (Python stdlib + SQLite lokal) | [Flow State & Physical ERD](https://www.figma.com/board/NW0dP6bqcov9fC3DYodl16) | 8/8 `unittest` lulus (`0.323s`) + CLI smoke test |
| 2026-11-25 | Web Development | [umkm-laundry-kasir](https://github.com/DAliRIJTK/umkm-laundry-kasir) | Web kasir laundry kiloan/satuan, antrean & gerbang pelunasan, rekap kas Tunai/QRIS/Transfer, & pelacak status publik `/track` (Node.js 22 + SQLite lokal) | [UI & Design System](https://www.figma.com/design/FX4WJtTvwhqv3p1vwrbSHA) · [Flow, ERD & Arsitektur](https://www.figma.com/board/7fQLodoePW6RCyqNiWfHLG) | 23/23 `node --test` lulus + QA browser (`1440px` & `390px`) |
| 2026-11-26 | Mobile Engineering | [umkm-bengkel-servis](https://github.com/DAliRIJTK/umkm-bengkel-servis) | Aplikasi kasir bengkel motor, antrean Work Order, stok sparepart atomik, gerbang pelunasan DP/tagihan, PIN Admin PBKDF2-HMAC-SHA256, & rekap kas Tunai/QRIS/Transfer (Flutter + JSON Atomik + Skema PostgreSQL) | [FigCraft Arsitektur, ERD, Design System & Layar](https://github.com/DAliRIJTK/umkm-bengkel-servis/blob/main/docs/design/design.figcraft) | 21/21 `flutter test` lulus + `dart analyze` bersih (`0` isu) |
| 2026-11-27 | Web Development | [umkm-katering-po](https://github.com/DAliRIJTK/umkm-katering-po) | Web manajemen pre-order katering DapurRantang: katalog publik & kalkulator DP, pelacak `/lacak`, kunci kuota box harian, gerbang DP 30% & pelunasan 100%, agregasi daftar belanja BOM, & Admin PIN scrypt/HMAC (Next.js 15 + TypeScript + Tailwind v4 + PGlite) | [FigCraft Arsitektur, ERD, Design System & Layar](https://github.com/DAliRIJTK/umkm-katering-po/blob/main/docs/design/design.figcraft) | 30/30 `vitest` lulus + `tsc --noEmit` + `next build` + QA Chrome (`1440px` & `390px`) |
| 2026-11-28 | Mobile Engineering | [umkm-depot-galon-lpg](https://github.com/DAliRIJTK/umkm-depot-galon-lpg) | Aplikasi mobile Flutter TirtaGas untuk depot air isi ulang & pangkalan LPG UMKM: append-only WAL SHA-256 hash-chained, kekekalan aset wadah, gerbang tutup shift kurir, kontrol limit piutang & pengingat WA, PIN Admin PBKDF2-HMAC-SHA256, & blueprint Firebase Local Emulator | [FigCraft Arsitektur, ERD, Design System & Layar](https://github.com/DAliRIJTK/umkm-depot-galon-lpg/blob/main/docs/design/design.figcraft) | 17/17 `flutter test` lulus + `dart analyze` bersih (`0` isu, WCAG Light/Dark, `1.6x`, Lanskap) |

## Pola Pengerjaan Harian
1. **Rencana Awal & Analisis Sistem**: Rumusan masalah UMKM, perbandingan aplikasi serupa, analisis aktor, & diagram flow state.
2. **Perancangan Database & Desain**: Model konseptual, logikal, fisik (ERD), plus desain UI di Figma / diagram arsitektur di FigJam.
3. **Implementasi & Loop Pengujian (3+ Putaran)**: Pengembangan bertahap dengan commit per iterasi, code review, cek keamanan, & validasi data simulasi UMKM.
4. **Dokumentasi**: `README.md` di tiap repositori proyek.

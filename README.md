# Daily UMKM Projects

Katalog proyek harian untuk solusi praktis UMKM Indonesia — dikerjakan dengan rotasi **Data Engineering → Web Development → Mobile Engineering**, dilengkapi desain sistem/diagram di Figma & FigJam serta pengujian otomatis.

## Daftar Proyek

| Tanggal | Track | Proyek | Solusi UMKM | Desain Figma / FigJam | Status Tes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-11-24 | Data Engineering | [umkm-kas-margin-etl](https://github.com/DAliRIJTK/umkm-kas-margin-etl) | Normalisasi ekspor transaksi kotor, karantina anomali, rekonsiliasi Tunai/QRIS/Transfer, & hitung margin harian per SKU (Python stdlib + SQLite lokal) | [Flow State & Physical ERD](https://www.figma.com/board/NW0dP6bqcov9fC3DYodl16) | 8/8 `unittest` lulus (`0.323s`) + CLI smoke test |

## Pola Pengerjaan Harian
1. **Rencana Awal & Analisis Sistem**: Rumusan masalah UMKM, perbandingan aplikasi serupa, analisis aktor, & diagram flow state.
2. **Perancangan Database & Desain**: Model konseptual, logikal, fisik (ERD), plus desain UI di Figma / diagram arsitektur di FigJam.
3. **Implementasi & Loop Pengujian (3+ Putaran)**: Pengembangan bertahap dengan commit per iterasi, code review, cek keamanan, & validasi data simulasi UMKM.
4. **Dokumentasi**: `README.md` di tiap repositori proyek.

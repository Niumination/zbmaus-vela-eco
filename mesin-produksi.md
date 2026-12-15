# Mesin Produksi — Kitab Surgawi

> Ringkasan operasional. Detail: `CATATAN-MESIN-PRODUKSI.md`. Diperbarui 14 Desember 2026.

| Item | Nilai |
|------|-------|
| Riset & jadwal | Senin 07:00 WIB — `61f30e61-c25a-49e9-86bb-7f5cbf3f5296` |
| Produksi dokumenter | Kamis 10:00 WIB — `e71db9c1-84d6-482a-b40b-e7d193322a78` |
| Routine lama | `5af330ca-15f2-41f8-8c83-a2cf1dd9e1d6` — disabled |
| Storage | harian 03:00 WIB — `b2e9a760-67bf-4fe2-9c40-7b7da725a0b4` |
| Voice backend | `edge` (edge-tts id-ID) |
| YouTube | helper OAuth lokal `/opt/yt-oauth/` |
| Motionmaxxing | uji A/B saja |
| Distribusi | Facebook Page Kitab Surgawi + Short/Reels |

Alur: riset (Senin) -> produksi (Kamis) -> QC -> uji A/B bila perlu -> distribusi.
Kredensial hanya di `zbmaus-vela-secrets`, tidak di repo publik ini.

- Status 12 Des 2026: views Short drop ~95% (26/49/78 RSS vs pola DOA 1195-1618) + jeda upload 9 hari; pelajaran kembali ke pola judul DOA. Evaluasi 15:30 + Penjaga 15:45 completed (HELPER_MISSING=1, RSS+FB proksi). Paket Short 12 Des pola DOA siap, upload menunggu VPS.
- 30 Nov: e766f013 Persiapan Growth Gratis Harian (18:00 WIB) — materi GRATIS, tanpa iklan, tanpa persetujuan. Total 20 routine (17 aktif + 3 arsip paused di detail; ringkasan 21 trigger incl. ZB once cek Growth).

- Status 14 Des 2026: Persiapan Growth completed (file growth-gratis-harian-2026-12-14 di Local VM); Sebaran Mikro failed (Meta HTTP 503); Jadwal Senin failed (rencana parsial tersimpan, cek VPS); Penjaga completed (cek VPS); Cek GitHub completed (100 repo, 11 aktif); helper /opt/yt-oauth/ tidak ada di VM, VPS jalur resmi.

- Status 15 Des 2026: Persiapan Growth completed (file growth-gratis-harian-2026-12-15 di Local VM); paket Short 15 Des DEGRADED sub/paket-short-2026-12-15.md (Istighfar 100x, upload menunggu VPS); Cross-post NOTHING NEW completed; Penjaga + Evaluasi completed (HELPER_MISSING=1, RSS+FB proksi); Sebaran Mikro completed pre-flight (paket mikro tidak ada di VM); Balasan Komentar completed; helper /opt/yt-oauth/ tidak ada di VM, VPS jalur resmi.

# Mesin Produksi — Kitab Surgawi

> Ringkasan operasional. Detail: `CATATAN-MESIN-PRODUKSI.md`. Diperbarui 31 Desember 2026.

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
- Status 15 Des 2026: Growth completed (file growth-gratis-harian-2026-12-15 di Local VM); Monitoring DEGRADED paket siap (upload menunggu VPS); Cross-post/Balasan/Evaluasi/Penjaga completed; Sebaran Mikro pre-flight STOP; Jadwal Senin failed streak 3; Storage failed disk 88%; Cek GitHub completed (100 repo, 9 aktif); helper /opt/yt-oauth/ tidak ada di VM, VPS jalur resmi.
- Status 25 Des 2026: Local VM rusak (error "The existing Local VM is missing safety limits; recreate it (App Settings → Computers)") sejak 24 Des → SEMUA routine YouTubeGrowth gagal sebelum mulai (Monitoring streak 11, Storage 11, Jadwal Senin 3, Dokumenter Kamis 2, Penjaga 10, Evaluasi 10, Laporan Jumat 2, Cross-post 20, Balasan 20, Sebaran Mikro 10, Growth 10). Satu-satunya yang hijau: Cek GitHub harian ZB (13 commit, 6 repo aktif, 0 PR/issue) dan Morning Brief Nova; webhook humanoid 595 calls terakhir 24 Des completed.
- Status 31 Des 2026: Local VM masih rusak "missing safety limits" sejak 24 Des → semua routine produksi YouTubeGrowth tetap gagal. Sinkronisasi eco berjalan tanpa dependensi VM (via GitHub API). Semua 8 bot di model opencode free tier per 31 Des.

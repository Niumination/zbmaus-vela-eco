# CHANGELOG — zbmaus-vela-eco

## [2026-12-07] — Sinkronisasi & Backup Harian Ekosistem zbmaus (ke-9)

### Added
- **ecosystem/bots.json v1.9.0** — 8 bot (ZB + 7 specialist), model terkini per bot, connectedApps, skills.
- **ecosystem/triggers.json v2.9.0** — 16 trigger total: ZB 4, ZbmausHumanoid-Vercel 1, YouTubeGrowth 6, Nova 1, AsnAdmin 0, IslamicEdu Kids 0, Kaggle-Qwen 0, Superpowers Engineer 0.
- **ecosystem/integrations/connected_apps.json** — 12 app: 5 connected (GitHub, YouTube, Facebook, Instagram, Vercel, Kaggle, BoldSign), 4 not_connected (Gmail, Calendar, Slack, Notion), 1 native (Data Engine). YouTube via helper OAuth lokal sejak revoke 19 Nov 2026.

### Changed
- **ecosystem/bots.json** — version bump 1.8.0 → 1.9.0, timestamp updated.
- **ecosystem/triggers.json** — version bump 2.8.0 → 2.9.0, failure streaks updated (Sebaran Mikro 3x, Persiapan Growth 4x, Storage Cleanup 3x, Sinkronisasi 6x, Morning Brief Nova 1x).
- **connected_apps.json** — status Gmail/Calendar/Slack/Notion diperjelas not_connected, YouTube note OAuth helper.

### Issues Found
- Rutinitas Sinkronisasi & Backup Harian gagal 6x berturut (rate limit free-tier).
- YouTubeGrowth routines gagal: Sebaran Mikro (3x), Persiapan Growth (4x), Storage Cleanup (3x) — blocker: tidak ada VM/computer terpasang di percakapan.
- Morning Brief Nova gagal 1x (rate limit).
- Mitigasi limit model trigger aktif (limit_reset, once).

### Commits
- bots.json: cc256bee605ea2fa779819261ad80211c00942c3
- triggers.json: 8bfde06bff92e3723c0ffdecee4d18f69d3b1b31
- connected_apps.json: 81466e7a2b474493f6c2cb0e8f522c7937e89816

## [2026-12-06] — Backup ekosistem zbmaus lengkap

### Added
- **ecosystem/bots.json v1.8.0** — Konfigurasi lengkap 8 bot (ZB + 7 specialist).
- **ecosystem/triggers.json v2.8.0** — 13 trigger total.
- **ecosystem/integrations/connected_apps.json** — 12 app.
- **ecosystem/memory/team_memory.json** — 11+ catatan tim.

### Issues Found
- Rutinitas Sinkronisasi & Backup Harian gagal 6x berturut (rate limit free-tier).
- YouTubeGrowth routines gagal: Sebaran Mikro (3x), Persiapan Growth (4x), Storage Cleanup (3x).
- Morning Brief Nova gagal 1x.


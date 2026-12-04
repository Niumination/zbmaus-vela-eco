# Ekosistem zbmaus — Status Saat Ini
> Generated 5 Desember 2026. Sumber kebenaran: data live tool agents. Repo ini artefak turunan.

| Item | Jumlah | Keterangan |
|------|--------|------------|
| Bot | 8 | Semua aktif, department General |
| Routine/trigger | 20 | 17 enabled, 3 disabled |
| Skill | 4 | omb-bot-creation, omb-ecosystem-sync, omb-routine-scheduling, superpowers-workflow |
| App terhubung | 7 | GitHub, YouTube, Facebook, Instagram, Vercel, Kaggle, Boldsign |
| Room | 0 | Belum ada |
| Catatan tim | 14 | accepted |
| Repo zbmaus | 6 | eco, secrets, vela, asn-admin, zbmaus-humanoid, zbmaus-kitab-surgawi |

## Koreksi 5 Des
- ecosystem/routines/triggers.json v2.6.0: 20 trigger (sebelumnya 18). Routine baru 50bbd507 (Sebaran Mikro EP-005, 13:00 WIB) dan 43f926b2 (ZB limit_reset mitigasi) ditambahkan; lastRun/failureStreak diperbarui ke live.
- ecosystem/bots.json v1.6.0: stats 20/17/3, model diverifikasi ulang; aktif thread model ZB = gemini-3.8-flash (Antigravity).
- Perhatian: sinkronisasi 4 Des gagal ke-4x (rate limit/404 model gratis) — routine e4394ce5. Banyak rutinitas Kitab Surgawi gagal karena tidak ada akses VM di turn tersebut.

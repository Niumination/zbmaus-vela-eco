# Ekosistem zbmaus — Status Saat Ini
> Generated 6 Desember 2026. Sumber kebenaran: data live tool agents. Repo ini artefak turunan.

| Item | Jumlah | Keterangan |
|------|--------|------------|
| Bot | 8 | Semua aktif, department General |
| Routine/trigger | 20 | 17 enabled, 3 disabled |
| Skill | 4 | omb-bot-creation, omb-ecosystem-sync, omb-routine-scheduling, superpowers-workflow |
| App terhubung | 7 | GitHub, YouTube, Facebook, Instagram, Vercel, Kaggle, Boldsign |
| Room | 0 | Belum ada |
| Catatan tim | 14 | accepted |
| Repo zbmaus | 6 | eco, secrets, vela, asn-admin, zbmaus-humanoid, zbmaus-kitab-surgawi |

## Koreksi 6 Des
- ecosystem/routines/triggers.json v2.7.0: 20 trigger. Perbaikan bot assignment: 50bbd507 → YouTubeGrowth Kitab Surgawi (sebelumnya None), 43f926b2 → ZB (sebelumnya None). failureStreak diperbarui ke live 5 Des. e4394ce5 sinkronisasi failureStreak 4 (rate limit/404 free model); banyak rutinitas Kitab Surgawi gagal karena tidak ada VM (aa2deb00, b2e9a760, 15714d6a, 3bdb8754, e766f013, 4fbc7fa4, 6a5fd5fa, 35244f11, 50bbd507). e71db9c1 sukses: EP-005 Ibnu Khaldun tayang 3 Des. Nova Morning Brief c80996f3 sukses 5 Des.
- ecosystem/bots.json v1.7.0: stats 20/17/3; model diverifikasi ulang; aktif thread model ZB = gemini-3.8-flash (Antigravity); trigger bot assignments corrected.
- Perhatian: sinkronisasi 5 Des gagal ke-5x (rate limit/404 model gratis) — routine e4394ce5. Banyak rutinitas Kitab Surgawi gagal karena tidak ada akses VM di turn tersebut.
- YouTubeGrowth: 4 rutinitas harian gagal karena tidak ada akses VM (butuh curl, python3, sudo -n /opt/yt-oauth/). Token YouTube Composio revoked (403), operasi via helper OAuth lokal.
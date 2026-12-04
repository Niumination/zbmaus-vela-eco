## 5 Desember 2026 — Sinkronisasi harian (v1.6.0 / v2.6.0)

Inventarisasi live: 8 bot, 20 trigger (17 aktif, 3 nonaktif), 4 skill, 7 app terhubung, 14 catatan tim, 0 room, 6 repo zbmaus. Urutan kumpulkan → audit → tulis eco → backup secrets → verifikasi dijalankan.

- ecosystem/routines/triggers.json v2.6.0: 20 trigger. BARU: 50bbd507 (Sebaran Mikro EP-005 Ibnu Khaldun, 1 klip/hari, 13:00 WIB, aktif) dan 43f926b2 (ZB, mitigasi limit model, limit_reset opencodeGo). lastRun & failureStreak diperbarui ke data live 4 Des: e4394ce5 sinkronisasi failureStreak 4 (rate limit/404 free model); banyak rutinitas Kitab Surgawi gagal karena tidak ada VM (a008e49f, b2e9a760, 15714d6a, aa2deb00, 3bdb8754, e766f013, 4fbc7fa4, 6a5fd5fa, 35244f11). e71db9c1 sukses: EP-005 Ibnu Khaldun tayang 3 Des.
- ecosystem/bots.json v1.6.0: stats 20/17/3; model diverifikasi ulang (YouTubeGrowth & Superpowers → kilo/kilo-auto/free, Nova → agnes/agnes-3.0-flash, sisanya agnes-2.5-flash); aktif thread model ZB = gemini-3.8-flash (Antigravity); trigger baru ditambahkan.
- Audit kredensial: PAS — tidak ada token/secret/cookie di file publik yang ditulis; kredensial tetap di repo privat.
- Backup privat: SYNC-2026-12-05.md + routines/triggers-snapshot.json & bots.json di zbmaus-vela-secrets.

## 30 November 2026 — Sinkronisasi harian (v1.5.0 / v2.5.0)

Inventarisasi live: 8 bot, 18 trigger (15 aktif, 3 nonaktif), 4 skill, 7 app terhubung, 14 catatan tim, 0 room, 6 repo zbmaus. Urutan kumpulkan → audit → tulis eco → backup secrets → verifikasi dijalankan.

- ecosystem/routines/triggers.json v2.5.0: 18 routine; menambah e766f013 (Persiapan Growth Gratis Harian, cron 0 18 * * * Asia/Jakarta, enabled, timeout 30); stats 18/15/3; lastRun terakhir disegarkan dari data live.
- ecosystem/bots.json v1.5.0: stats 18/15/3; model diverifikasi; active thread model ZB dicatat; trigger baru ditambahkan ke roster YouTubeGrowth.
- Instruction baru: ecosystem/routines/instructions/e766f013-66d8.md dan .zbmaus/instructions/e766f013.md.
- Addendum 29 Nov pada 6 instruction files (15714d6a, 3bdb8754, 61f30e61, e71db9c1, 35244f11, aa2deb00): koreksi jadwal cron, target 1 juta tayangan, Seri Tokoh Muslim 3x/minggu, 9 mikro-klip 1-3-9, dokumenter Kamis 10:00, PUBLISHED-MAP.json, QC gates.
- ecosystem/mesin-produksi/CATATAN-MESIN-PRODUKSI.md: bagian 27-29 Nov (caption_hook_gate.py, _check_av_sync(), motionmaxxing ditolak, helper OAuth lokal).
- ECOSYSTEM-STATUS.md, CATATAN-MESIN-PRODUKSI.md, mesin-produksi.md: angka dan tanggal disegarkan.
- Backup privat: SYNC-2026-11-30.md, bots.json, routines/triggers-snapshot.json di zbmaus-vela-secrets.

## 29 November 2026 — Sinkronisasi harian & koreksi drift registry (v1.4.0 / v2.4.0)

Inventarisasi live: 8 bot, 17 trigger (14 aktif, 3 nonaktif), 4 skill, 7 app aktif, 13 catatan tim, 0 room, 6 repo zbmaus. Urutan kumpulkan → audit → tulis eco → backup secrets → verifikasi dijalankan.

- ecosystem/routines/triggers.json v2.4.0: 17 trigger lengkap; menambah b2e9a760 (bersih-bersih storage 03:00) dan e71db9c1 (dokumenter Kamis 10:00); 5af330ca dikoreksi jadi disabled; waktu jalan terakhir disegarkan dari data live.
- Dua file instruksi baru: ecosystem/routines/instructions/b2e9a760-b917.md dan e71db9c1-84d6.md.
- ecosystem/bots.json v1.4.0: stats 17/14/3, model Superpowers Engineer = opencode/seaglass-alpha-free, tanggal verifikasi 29 Nov.
- ecosystem/skills/catalog.md: koreksi model Superpowers Engineer.
- connected_apps.json, ECOSYSTEM-STATUS.md, CATATAN-MESIN-PRODUKSI.md, mesin-produksi.md, dan indeks .zbmaus/raw diperbarui tanggalnya.
- Koreksi hitungan: 3 routine nonaktif (2f8d2271, 5630e281, 5af330ca), bukan 2 — snapshot sebelumnya keliru.
- Audit kredensial: tidak ada token, password, cookie, private key, atau env sensitif di file publik yang ditulis.

# CHANGELOG — zbmaus-vela-eco

## 28 November 2026 — Koreksi sinkronisasi harian (v1.5.0 / v2.4.0)

Seteco ter-push, verifikasi menemukan ketidaksesuaian dengan data live. Koreksi berikut di-commit sebelum backup secrets:

- `bots.json` v1.5.0: seluruh ID bot diganti UUID asli dari `agents_list_bots`; nama lengkap YouTubeGrowth Kitab Surgawi; department General; 8 bot aktif.
- `triggers.json` v2.4.0: 17 trigger dengan UUID penuh. `b2e9a760` = bersih-bersih storage harian 03:00 (bukan dokumenter); `e71db9c1` = produksi dokumenter Kamis 10:00 (bukan riset Senin); riset Senin = `61f30e61` 07:00. Stats 17 total / 15 enabled / 2 disabled.
- `team_memory` v1.3.0: 13 kunci asli dari `session_search scope=team`, menggantikan kunci buatan pada v1.2.0.
- Instruksi routine diperbaiki: `15714d6a` cross-post FB/IG, `61f30e61` riset mingguan, `aa2deb00` monitoring harian, `5af330ca` arsip disabled, `b2e9a760` storage cleanup, `e71db9c1` produksi Kamis.
- Instruksi baru untuk routine ZB/Nova/humanoid: `e4394ce5`, `a008e49f`, `e0c1a6d9`, `c80996f3`, `04522463`, `3bdb8754`, `6a5fd5fa`, `35244f11`, `4fbc7fa4`, `arsip-once`.
- `mesin-produksi.md` & `CATATAN-MESIN-PRODUKSI.md`: aturan produksi dikoreksi.
- `connected_apps.json`: Boldsign ditambahkan; catatan token YouTube Composio revoked.

## 28 November 2026 — Sinkronisasi awal (v1.4.0 / v2.3.0)

- Inventarisasi 8 bot, 17 routine, 4 skill, 13 catatan tim, 5+ repo zbmaus, mesin produksi Kitab Surgawi.
- Commit eco: 8f5a94b, d9a8631, 7b2996c.
- Audit kredensial eco: PASS.

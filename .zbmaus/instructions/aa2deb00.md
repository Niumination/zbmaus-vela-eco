# Monitoring & Produksi Postingan Harian Kitab Surgawi — aa2deb00

> YouTubeGrowth Kitab Surgawi — harian 09:00 WIB — enabled.

Pantau performa kanal, produksi Short harian (1 upload 09:00 WIB), dan pastikan entri peta tayang terbaru. YouTube wajib via helper OAuth lokal; token Composio sudah revoked (403). Jangan menaruh kredensial di repo publik.

PEMBARUAN 29 Nov 2026 (dari instruksi live): CATAT TAYANG WAJIB — setelah video terverifikasi public/processed, tambahkan entri 'nama folder produksi': 'VIDEO_ID' ke produksi/PUBLISHED-MAP.json; tanpa entri ini file mentah tidak akan dibersihkan routine storage. MAKSIMAL 1 upload YouTube per hari (cek playlist uploads sebelum unggah), dilarang klip teaser dokumenter di slot Short harian; bila terpaksa memakai klip dokumenter, 3 detik pertama wajib memuat TAHUN + TEMPAT + ANGKA. QC gates yang berlaku: caption_hook_gate.py (3 detik pertama wajib angka/dalil/tahun/tempat/ukuran) dan _check_av_sync() (audio tidak boleh berakhir >0,6 detik setelah video). Render 720x1280 engine-v3 dengan voice_backend='edge'; eksperimen suara lain dan motion graphic/3D/parallax/tipografi kinetik DIBEKUKAN. Short 29 Nov uN4myfpWVsg lolos QC PASS 0 temuan (LUFS -16,05; TP -1,47; coverage 97,8%; dHash min 23/64).

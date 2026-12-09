feat: rilis 0.98.0 — kanal pembaruan dan dokumen .docx bersiap Field-Dokumen terbaru

Menaikkan versi 0.97.19+182 → 0.98.0+184 lewat tool/release.sh penuh
(2019 test hijau, layout, tanda tangan, konfigurasi awan, ABI, daftar
pemariksaan). Entri Riwayat Pembaruan 0.98.0 ditambahkan sehingga
fix50_test berhenti menolak gerbang rilis.

tool/buat_manifest_pembaruan.py dibenahi menghadapi konsol Windows:
cp1252 tidak punya karakter ✓, sehingga langkah terakhir mati SETELAH
latest.json tertulis benar (I-192) — kelas kegagalan dua mesin yang
sama dengan I-133. Sekarang dipaksakan UTF-8 dengan errors=replace.

Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>


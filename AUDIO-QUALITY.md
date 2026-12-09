# Hasil audit kualitas audio

Seluruh 66 katalog publik dan 1.189 pasal cocok dengan aset GitHub: nama, ukuran byte, checksum SHA-256 dan URL. Semua 1.189 URL memberi HTTP 206 untuk bytes 0–1023 dan ukuran total yang sesuai.

Hasil terbaru: 748 MP3 lolos decoding dan 441 masih perlu diperbaiki. Sebanyak 155 pasal dalam 17 kitab sudah diganti dengan sumber valid; 115 disalin dari MP3 dan 40 dikonversi dari AAC/MP4 ke MP3 128 kbps. Semua output diperiksa ulang hingga akhir dan SHA-256 aset GitHub cocok. Lihat audio-repairs.json untuk asal dan proses setiap perbaikan, serta audio-issues.csv untuk pasal tersisa.

Status katalog:
- `availability: available` berarti aset dapat diunduh.
- `tracks[].playback_check: decode_clean` berarti lolos decoding teknis.
- `tracks[].playback_check: needs_repair` berarti belum layak dianggap siap diputar.
- `books[].audio_quality` merangkum jumlah pasal yang lolos dan perlu diperbaiki.

Aplikasi sebaiknya menandai/menonaktifkan pemutaran entri `needs_repair` sampai ada file pengganti yang valid. `decode_clean` tidak membuktikan isi narasi lengkap dan tidak menggantikan pengujian pemutar Android.

Tidak ditemukan header Access-Control-Allow-Origin pada respons byte-range rilis yang diperiksa. Android native dapat memakai HTTP; web yang mengambil audio melalui JavaScript/Web Audio perlu diuji tersendiri atau memakai origin/CDN dengan CORS yang sesuai.

Perbaikan mengganti MP3 rusak dengan sumber pengganti yang lolos decoding; konversi hanya dilakukan atas AAC pengganti yang valid. File lokal asli dipertahankan. Pemeriksaan teknis belum membuktikan kesesuaian semua ayat/narasi, dan pengujian Sabatku di Android tetap diperlukan.


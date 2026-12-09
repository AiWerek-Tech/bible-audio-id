# Hasil audit kualitas audio

Seluruh 66 katalog publik dan 1.189 pasal cocok dengan aset GitHub: nama, ukuran byte, checksum SHA-256 dan URL. Semua 1.189 URL memberi HTTP 206 untuk bytes 0–1023 dan ukuran total yang sesuai.

593 MP3 selesai didekode FFmpeg tanpa pesan error. 596 MP3 mencatat error decoding/probe. Di antaranya 372 gagal dikenali FFprobe. Aset GitHub sama dengan sumber lokal berdasarkan SHA-256; mengunggah ulang file sumber yang sama tidak memperbaiki masalah.

Status katalog:
- `availability: available` berarti aset dapat diunduh.
- `tracks[].playback_check: decode_clean` berarti lolos decoding teknis.
- `tracks[].playback_check: needs_repair` berarti belum layak dianggap siap diputar.
- `books[].audio_quality` merangkum jumlah pasal yang lolos dan perlu diperbaiki.

Aplikasi sebaiknya menandai/menonaktifkan pemutaran entri `needs_repair` sampai ada file pengganti yang valid. `decode_clean` tidak membuktikan isi narasi lengkap dan tidak menggantikan pengujian pemutar Android.

Tidak ditemukan header Access-Control-Allow-Origin pada respons byte-range rilis yang diperiksa. Android native dapat memakai HTTP; web yang mengambil audio melalui JavaScript/Web Audio perlu diuji tersendiri atau memakai origin/CDN dengan CORS yang sesuai.

Audit ini tidak mengubah file MP3. Memotong atau mengonversi otomatis file yang rusak dapat menghilangkan narasi, sehingga penggantian sumber yang valid diperlukan sebelum menyatakan semua pasal lengkap.

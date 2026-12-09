# Integrasi Sabatku

Endpoint indeks: https://raw.githubusercontent.com/AiWerek-Tech/bible-audio-id/main/books.json

1. Unduh indeks dan pilih kitab menggunakan `id`, bukan nama berkas atau urutan array.
2. Buka `catalog_url`. Kolom `chapters` adalah jumlah pasal dan `tracks[].chapter` adalah nomor pasal (mulai 1).
3. Putar `tracks[].download_url` melalui pemutar Android yang mendukung HTTPS dan redirect (misalnya AndroidX Media3). URL GitHub mengarah ke server aset melalui redirect; gunakan URL katalog, jangan menyimpan URL tujuan redirect yang sementara.
4. Cache katalog lokal dan sediakan retry/backoff saat koneksi terputus atau server membatasi permintaan. Hindari memanggil GitHub API untuk setiap playback; URL katalog dan download bersifat publik.
5. Untuk mode offline, unduh file sementara, cocokkan ukuran byte dan SHA-256 dengan katalog, kemudian tandai file siap dipakai. Simpan file berdasarkan book ID dan chapter.
6. Uji playback, pause/resume, seek, background audio, notifikasi, Bluetooth, dan unduhan di perangkat Android sebelum merilis Sabatku.

## Skema

- `books[].availability`: `available` berarti pasal telah dipublikasikan.
- `book.testament`: `old` atau `new`.
- `tracks[].filename`: nama aset asli/publik, bukan sumber penentu pasal.
- `tracks[].size_bytes` dan `sha256`: integritas file.
- `filename_note`, bila ada: nama sumber tidak cocok dengan nomor pasal yang disimpulkan dari urutan track.

## Catatan isi

Nomor pasal Ezra 8, Nehemia 11, dan Hosea 5 ditentukan dari urutan track global karena akhiran nama file sumber salah. Pemeriksaan teknis tidak membuktikan bahwa narasi setiap berkas memuat seluruh ayat atau cocok dengan terjemahan teks Sabatku; bagian ini memerlukan pemeriksaan pendengaran/teks.

Pemutaran dan loncat posisi harus ditangani oleh pemutar, serta dicoba pada perangkat pengguna. GitHub Releases adalah sumber unduh publik; ketersediaan dan kecepatan jaringan tetap bergantung pada layanan dan koneksi.

## Kualitas pemutaran

Periksa `tracks[].playback_check`. Hanya `decode_clean` yang lolos pemeriksaan teknis; tandai/nonaktifkan entri `needs_repair` sampai file valid diterbitkan. `availability` hanya menyatakan bahwa aset bisa diunduh.

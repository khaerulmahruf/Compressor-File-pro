# Kompresor Pro — Web

Kompres dan konversi file langsung di browser. Semua proses berjalan di komputer pengguna, file tidak dikirim ke server mana pun.

## Fitur

**Kompres (dengan target ukuran)**
- Gambar: JPG/WEBP dengan pencarian kualitas otomatis, lalu perkecil resolusi jika perlu
- PDF: dirasterisasi per halaman dengan DPI dan kualitas yang diturunkan sampai target tercapai
- Desain: PSD dan AI dirasterisasi lalu dikompres
- Video dan audio: ffmpeg.wasm, bitrate dihitung dari durasi
- File lain: ZIP, dan jika masih melebihi target dipecah menjadi beberapa bagian

**Konversi**
- Gambar ke JPG, PNG, WEBP, PDF; banyak gambar bisa digabung menjadi satu PDF
- PDF ke PNG, JPG, WEBP per halaman, atau ke TXT
- PSD ke PNG, JPG, WEBP, PDF
- AI ke PDF (vektor tetap vektor), PNG, JPG, WEBP
- Video ke MP4, MP3, WAV, M4A; audio ke MP3, WAV, M4A

## Deploy ke GitHub Pages

1. Buat repository baru di GitHub, misalnya `kompresor-pro`.
2. Upload `index.html` dan `README.md` ke branch `main` (tombol **Add file → Upload files**).
3. Buka **Settings → Pages**.
4. Di bagian **Build and deployment**, pilih **Source: Deploy from a branch**, lalu **Branch: main** dan **/ (root)**. Klik **Save**.
5. Tunggu 1–2 menit, lalu buka `https://<username>.github.io/kompresor-pro/`.

Tidak ada server atau build step yang dibutuhkan, cukup file statis.

## Batasan versi web dibanding versi desktop

| Fitur | Web | Desktop |
|---|---|---|
| Kompres PDF dengan teks tetap bisa diseleksi | Tidak (teks menjadi gambar) | Ya, dengan Ghostscript |
| CorelDRAW (.cdr) | Tidak | Ya, dengan Inkscape |
| SVG output | Tidak | Ya, dengan Inkscape |
| GIF, ICO, TIFF, BMP output | Tidak | Ya |
| InDesign (.indd) | Tidak | Tidak (ekspor PDF dulu) |
| Video/audio | Ya, lebih lambat | Ya, lebih cepat |
| File sangat besar (>500 MB) | Terbatas memori browser | Lebih baik |

Catatan lain:
- Video pertama kali memuat ffmpeg.wasm (±30 MB) dari CDN. Setelah itu tersimpan di cache browser.
- Video dan audio diproses di satu thread, jadi file panjang bisa memakan waktu lama.
- Format yang tidak dikenali browser (misalnya TIFF pada sebagian browser) akan gagal dengan pesan di log.

## Teknologi

- [pdf.js](https://mozilla.github.io/pdf.js/) untuk membaca PDF
- [pdf-lib](https://pdf-lib.js.org/) untuk membuat PDF
- [ag-psd](https://github.com/Agamnentzar/ag-psd) untuk membaca PSD
- [ffmpeg.wasm](https://ffmpegwasm.netlify.app/) untuk video dan audio
- [JSZip](https://stuk.github.io/jszip/) untuk ZIP

Versi library di `index.html` sudah dikunci (pinned). Untuk memperbarui, ganti nomor versi di URL CDN.

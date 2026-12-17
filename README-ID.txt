# SALEHUDDIN CREATOR — Hybrid AI Full Story
## Fitur
- PWA responsif untuk Android, iOS Add to Home Screen, Windows Edge install.
- Generator cerita lokal: premis, sinopsis, struktur 3 babak, karakter, adegan, dialog, visual prompt, motion prompt.
- Storyboard, pengelolaan karakter, simpan otomatis browser, ekspor/impor JSON, ekspor TXT.
- AI Image/Video Studio mengirim request ke backend jika dikonfigurasi.
- Provider Center membuka Google Flow, Dreamina, Kling AI secara manual.

## Batasan integrasi
GitHub Pages hanya hosting statis. HTML ini tidak bisa login ke akun Flow/Dreamina/Kling, mengakses kredit gratis, atau mengendalikan antarmuka privat pihak ketiga. Mode manual membuka situs resmi dan prompt disalin. Generate otomatis membutuhkan backend milik pengguna yang memanggil API resmi/provider yang memang memberi akses API. Simpan API key di server, bukan HTML publik.

## Kontrak backend
Base URL di menu Backend Settings. Backend HTTPS harus mengaktifkan CORS untuk domain GitHub Pages.
- POST /api/story: {title,prompt,genre,scenes,style,fullStory:true} -> {text,characters:[...],scenes:[...]}
- POST /api/image: {prompt,ratio,provider} -> {imageUrl} atau {imageBase64}
- POST /api/video: {prompt,duration,provider,ratio,referenceImage} -> {videoUrl} atau {jobId}
- GET /health untuk tes.
Jika memakai jobId, tambahkan polling status di backend dan sesuaikan frontend.
Target film 10 menit adalah total durasi proyek; batas setiap klip mengikuti provider. Penggabungan klip memerlukan editor video atau backend render terpisah.

## Update GitHub dari Android
1. Ekstrak ZIP.
2. Buka repository salehuddin22-studio > Add file > Upload files.
3. Upload/replace index.html, manifest.webmanifest, sw.js, README-ID.txt dan folder icons.
4. Commit changes ke main.
5. Pastikan Settings > Pages memakai main dan /(root).
6. Tunggu Actions pages build and deployment centang hijau.
7. Buka URL Pages. Jika versi lama masih muncul, buka mode samaran atau hapus cache situs.

## Keamanan
Jangan memasukkan API key provider ke HTML, localStorage, atau repository publik. Token sesi yang disediakan hanya untuk autentikasi backend milik sendiri.

# Animal Math Race — JavaScript Edition (Netlify)

Game ini merupakan versi JavaScript dari Animal Math Race Python. Fitur: 30 karakter hewan, nama bebas, room hingga 30 pemain, soal matematika, 5 tema arena, musik lobby dan balapan, suara kemenangan/kekalahan, timer dan papan skor.

## Cara upload agar room multiplayer berfungsi

**Gunakan deployment GitHub → Netlify (bukan sekadar upload HTML).**

1. Ekstrak ZIP.
2. Buat repository GitHub, upload semua isi folder `animal_math_netlify` ke root repository (termasuk `package.json`, `netlify.toml`, `public/`, dan `netlify/functions/`).
3. Di Netlify pilih **Add new project → Import an existing project**, pilih GitHub dan repository.
4. Build command `npm install`, Publish directory `public`. Konfigurasi sudah tersedia di `netlify.toml`.
5. Deploy. Buka URL `*.netlify.app`, pilih karakter, klik **Buat Room** dan bagikan kode room.

## Cara kerja
- Frontend: `public/index.html` + `public/app.js`.
- Backend: Netlify Function `netlify/functions/game.mjs`.
- Penyimpanan: Netlify Blobs (site-wide, strong consistency) untuk room, skor, soal, dan identitas sesi.
- Update papan skor menggunakan polling sekitar 1,7 detik, bukan WebSocket.
- Soal dan pengecekan jawaban dilakukan pada backend.

## Batasan
- Ini prototipe multiplayer. Belum diuji di deployment Netlify nyata, sehingga mungkin memerlukan penyesuaian saat deploy.
- Netlify Blobs dioptimalkan untuk banyak pembacaan dan sedikit penulisan. Penggunaan 30 pemain aktif dengan polling sering dapat menambah biaya/latensi. Pertimbangkan database realtime untuk produksi.
- Jika browser dimuat ulang, pemain harus masuk lagi dan akan menjadi entri baru di lobby. Tidak ada akun/login.
- Room lama belum dibersihkan otomatis. Tidak ada leaderboard permanen.
- Jangan membuka `public/index.html` langsung sebagai `file://` untuk bermain online. Room memerlukan Netlify Function.

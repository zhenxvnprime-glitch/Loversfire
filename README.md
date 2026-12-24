# lovers.io, MVP

Prototype co-op 2 pemain: lawan zombie di kuburan, dari ronde 1 sampai big boss.

## Main lewat link (tanpa install)

Deploy sekali, lalu temen cukup buka link yang dikasih.

1. Bikin akun GitHub, lalu buat repository baru (misalnya `lovers-io`).
2. Extract file zip, lalu upload isi folder ke repository. Pastikan `package.json` ada di level paling atas, bukan di dalam folder lagi.
3. Bikin akun di render.com, pilih New lalu Web Service, dan connect repository tadi.
4. Isi Build Command dengan `npm install` dan Start Command dengan `npm start`. Pilih plan Free.
5. Klik Create Web Service. Render bakal ngasih link seperti `https://lovers-io.onrender.com`. Link itu yang dibagiin.

Catatan: plan gratis Render tidur setelah 15 menit tanpa pengunjung, jadi buka pertama kali bisa butuh sampai satu menit.

## Jalanin di laptop

1. Install Node.js versi LTS.
2. Di folder ini, jalankan `npm install`.
3. Jalankan `npm start`.
4. Buka http://localhost:3000 di dua tab browser.

## Kontrol

- Gerak: WASD atau panah
- Tembak: klik kiri ke arah mouse
- Tembakan terhalang batu nisan, pohon, dan rumah

## Catatan

- Damage, zombie, tabrakan, dan ronde dihitung di server (`server.js`). Client cuma ngirim input dan nampilin state.
- Peta ada di `public/map.js` dan dipakai server dan client sekaligus.
- Phaser diambil dari CDN, jadi butuh internet.
- Belum ada: kontrol sentuh untuk HP, mode battle royale, timer, zona mengecil, sistem gold dan diamond, matchmaking pasangan acak, dan rematch.

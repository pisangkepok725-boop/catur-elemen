# Arena Catur Elemen

Catur **AI vs AI** yang kamu tonton saja. Dua AI bertanding terus-menerus dengan level acak (1 sampai 4), dan belajar sendiri dari hasil tiap game.

## Fitur
- Level kedua AI diacak setiap game
- AI belajar: yang kalah menyalin sebagian gaya pemenang lalu bereksperimen
- Hasil belajar tersimpan di perangkat (localStorage)
- Efek elemen saat memakan bidak:
  - Pion: api
  - Kuda: petir
  - Gajah: es
  - Benteng: tanah
  - Ratu: air
  - Raja: cahaya
- Kecepatan bisa diatur (Lambat sampai Kilat), ada tombol Jeda dan Game baru
- Bisa dipasang ke layar utama HP (PWA)

## Cara memasang di layar utama (Android)
1. Buka link game di Chrome
2. Ketuk menu titik tiga
3. Pilih **Tambahkan ke layar utama** atau **Instal aplikasi**

## Catatan
- Belum ada rokade dan en passant
- Promosi pion selalu jadi Ratu

## Berkas
- `index.html`: seluruh game
- `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`: untuk pemasangan ke layar utama

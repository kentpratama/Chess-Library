# Chess Library

Situs catur buatan saya, Christopher Kent Pratama (Kentdoz). Awalnya cuma mau bikin rak buku catur digital, lalu lama-lama berkembang jadi tempat main, latihan, dan menganalisis partai.

**Coba langsung:** https://kentpratama.github.io/chess-library/

## Isinya

- **Main lawan bot** dari Elo 400 sampai sekitar 2000, dengan kontrol waktu bullet, blitz, dan rapid. Botnya saya tulis sendiri dalam JavaScript murni, tanpa Stockfish dan tanpa server.
- **Puzzle** mate dalam satu dan dua langkah, lengkap dengan rating puzzle.
- **Analisis partai.** Kamu bisa membuka lagi partaimu, melihat langkah yang meleset, mencoba variasi, dan melihat perkiraan akurasi.
- **Turnamen.** Arena dan Knockout setiap hari, plus Piala Gelar mingguan untuk mengejar gelar dari Pawn Master sampai Emperor Master. Semua pesertanya bot.
- **Rating, leaderboard, dan penghargaan** untuk bullet, blitz, rapid, dan puzzle.
- **Profil dengan grafik rating.** Kalau masuk dengan Google, progresmu ikut tersimpan di akun.
- **Buku pembukaan** dan pengaturan tampilan papan serta bidak.

## Cara kerjanya

Semuanya satu halaman statis: `index.html` ditambah beberapa berkas JSON. Mesin caturnya jalan di Web Worker langsung di peramban. Data permainan disimpan di `localStorage`. Login dan sinkronisasi akun memakai Firebase (Authentication dan Firestore). Tanpa login, situsnya tetap bisa dipakai penuh.

## Menjalankan sendiri

Cukup buka folder ini lewat server statis apa pun, misalnya:

```
python3 -m http.server 8000
```

lalu buka `http://localhost:8000`. Login Google hanya akan jalan di domain yang sudah didaftarkan di proyek Firebase.

## Kredit

- Set bidak: Colin M.L. Burnett (GPLv2+), Alexis Luengas (Apache 2.0), Maurizio Monge (MIT), Armando Hernandez Marroquin (GPLv2+), RhosGFX (CC0).
- Data pembukaan: [Lichess chess-openings](https://github.com/lichess-org/chess-openings) (CC0).
- Semua lawan di turnamen dan leaderboard adalah bot buatan situs ini, bukan pemain sungguhan.

## Tentang saya

Saya Kent. Lagi belajar bikin hal-hal teknis sambil main catur (rapid sekitar 1200 di Chess.com).

- Chess.com: https://www.chess.com/member/kentdoz
- Lichess: https://lichess.org/@/Kentdoz
- LinkedIn: https://www.linkedin.com/in/christopher-kent-pratama/
- GitHub: https://github.com/kentpratama

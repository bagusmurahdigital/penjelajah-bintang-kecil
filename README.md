# Penjelajah Bintang Kecil

[![make.fun · best-space-exploration-game-20261204-1200](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/bagusmurahdigital/penjelajah-bintang-kecil/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/bagusmurahdigital/penjelajah-bintang-kecil/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)

Entri untuk bounty make.fun **"Make the best space exploration game"** — [lihat halaman bounty di make.fun](https://make.fun/bounty/best-space-exploration-game-20261204-1200)
- Slug: `best-space-exploration-game-20261204-1200`
- Halaman bounty: https://make.fun/bounty/best-space-exploration-game-20261204-1200
- Hadiah: $175 USDC di escrow (50 tempat: juara 1 $35, juara 2 $20, juara 3 $14, juara 4 $11, juara 5 $7, juara 6–7 $5, juara 8–10 $4, juara 11–14 $3, juara 15–32 $2, juara 33–50 $1)
- Berakhir: **Senin 7 Des 2026, 20:00 WITA** (Senin 7 Des 2026, 12:00 UTC)
- File game: `game/index.html` — satu file self-contained. Semua gambar dibuat sendiri dengan canvas, tanpa network, tanpa aset eksternal, tanpa setup. Buka di browser desktop dan langsung main.

Game eksplorasi luar angkasa sederhana. Pemain mengendalikan sebuah kapal kecil di peta bintang, mengunjungi planet dan lokasi, mengumpulkan Kristal Energi, dan mencatat setiap penemuan di log kapal.

## Cerita

Di sudut galaksi yang tenang, sebuah kapal kecil berangkat mencari Kristal Energi — sumber cahaya yang membuat jalur antarbintang tetap menyala. Empat lokasi menunggu di peta: Planet Lumut yang bercahaya hijau, Bulan Es yang berkilau biru, Stasiun Karang yang sudah lama diam, dan Komet Emas yang melintas cepat.

Tidak ada musuh dan tidak ada batas nyawa di sini. Ini perjalanan santai: terbang dari satu titik ke titik lain, dengarkan cerita tiap lokasi, dan lengkapi log penemuanmu sampai keempat kristal terkumpul.

## Cara main

1. Buka `game/index.html` di browser (atau sajikan folder game dengan server statis sederhana, misal `python3 -m http.server` dari dalam folder `game/`).
2. Di layar judul, klik **Mulai Menjelajah** (atau tekan Enter).
3. Gerakkan kapal dengan **tombol panah / WASD**, atau **klik peta** — kapal akan terbang ke titik yang diklik.
4. Dekati sebuah planet/lokasi sampai masuk ke lingkaran kunjungannya. Kunjungan pertama memberi **1 Kristal Energi** dan menambah satu baris ke **Log Penemuan**, plus deskripsi lokasi di kotak komunikasi kapal.
5. Kunjungi keempat lokasi — Planet Lumut, Bulan Es, Stasiun Karang, Komet Emas — untuk menang.
6. Kartu menang menampilkan waktu, jumlah langkah/klik, dan kristal. Klik **Main Lagi** atau tekan **R** untuk mengulang. Tekan **M** atau tombol Suara untuk mematikan/menyalakan suara klik.

## HUD

- **Kristal Energi x/4** — jumlah kristal yang sudah dikumpulkan.
- **Lokasi x/4** — jumlah lokasi yang sudah dikunjungi.
- **Waktu** — timer sejak permainan dimulai, berhenti saat menang.
- **Langkah** — jumlah klik peta dan penekanan tombol gerak.
- **Log Penemuan** — 5 baris terakhir terlihat di bawah peta (minimal 3 baris selalu muat).

## Screenshot

Empat adegan di `shots.json` (file JPG dibuat saat bounty dibuka, dari mode `?shot=`):

1. `1-start.jpg` — `?shot=start`: layar judul "Penjelajah Bintang Kecil" di atas peta bintang.
2. `2-play.jpg` — `?shot=play`: kapal di tengah peta, HUD menunjukkan 2 kristal.
3. `3-dialogue.jpg` — `?shot=dialogue`: log berisi 2 penemuan, kotak komunikasi menampilkan deskripsi lokasi.
4. `4-win.jpg` — `?shot=win`: kartu menang dengan waktu, langkah, dan 4/4 kristal.

## Cara menjalankan

```sh
cd game
python3 -m http.server 8000
# buka localhost:8000/index.html di browser
```

Game ini satu file (`game/index.html`), tanpa library, tanpa aset eksternal, tanpa fetch — cukup dibuka langsung di browser juga bisa.

## Status bounty

Entri untuk bounty **"Make the best space exploration game"** ($175, 50 tempat, berakhir Senin 7 Des 2026 20:00 WITA). `vendor/makefun-game.ts` disalin dari kit bounty ini tanpa diubah (sha256 `dc671875…6129`). Screenshot 4/4 sudah diambil dari mode `?shot=` di Chromium headless dan diverifikasi tampilannya; simulasi logika 41/41 PASS (lihat CHECKS.md).

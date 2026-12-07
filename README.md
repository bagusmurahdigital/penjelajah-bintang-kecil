# Penjelajah Bintang Kecil

[![make.fun · best-space-exploration-game-20261204-1200](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/bagusmurahdigital/penjelajah-bintang-kecil/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/bagusmurahdigital/penjelajah-bintang-kecil/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)

Entri untuk bounty make.fun **"Make the best space exploration game"** — [lihat halaman bounty di make.fun](https://make.fun/bounty/best-space-exploration-game-20261204-1200).

## Bounty

- Slug: `best-space-exploration-game-20261204-1200`
- Halaman bounty: https://make.fun/bounty/best-space-exploration-game-20261204-1200
- Hadiah: **$175 USDC** di escrow, dibayar ke 50 tempat — juara 1 $35, juara 2 $20, juara 3 $14, juara 4 $11, juara 5 $7, juara 6–7 $5, juara 8–10 $4, juara 11–14 $3, juara 15–32 $2, juara 33–50 $1.
- Berakhir: **Senin 7 Des 2026, 20:00 WITA** (Senin 7 Des 2026, 12:00 UTC).

## Gamenya

Sebuah kapal kecil menjelajah peta bintang 1280x560. Empat lokasi menunggu untuk dikunjungi — Planet Lumut, Bulan Es, Stasiun Karang, dan Komet Emas. Setiap lokasi yang pertama kali dikunjungi memberi 1 Kristal Energi dan satu baris baru di Log Penemuan, lengkap dengan cerita singkatnya di kotak komunikasi kapal. Kunjungi keempatnya dan misi selesai.

Tidak ada musuh, tidak ada nyawa, tidak ada batas waktu yang menekan. Ini perjalanan santai: terbang dari satu titik ke titik lain, dengarkan cerita tiap lokasi, dan lengkapi logmu sampai keempat kristal terkumpul.

Game ini satu file (`game/index.html`) yang self-contained: semua gambar digambar sendiri dengan canvas, tanpa library, tanpa aset eksternal, tanpa network. Cukup dibuka di browser desktop dan langsung bisa dimainkan.

## Cerita

Di sudut galaksi yang tenang, sebuah kapal kecil berangkat mencari Kristal Energi — sumber cahaya yang membuat jalur antarbintang tetap menyala. Di peta menunggunya Planet Lumut yang bercahaya hijau, Bulan Es yang berkilau biru, Stasiun Karang yang sudah lama diam, dan Komet Emas yang melintas cepat meninggalkan jejak debu keemasan.

## Cara main

1. Buka `game/index.html` di browser (atau sajikan folder `game/` dengan server statis sederhana, misal `python3 -m http.server` dari dalam folder `game/`).
2. Di layar judul, klik **Mulai Menjelajah** (atau tekan Enter).
3. Gerakkan kapal dengan **tombol panah / WASD**, atau **klik peta** — kapal akan terbang sendiri ke titik yang diklik.
4. Dekati sebuah planet/lokasi sampai masuk ke lingkaran kunjungannya (lingkaran putus-putus di sekeliling planet). Kunjungan pertama memberi **1 Kristal Energi**, satu baris di **Log Penemuan**, dan deskripsi lokasi di kotak komunikasi kapal.
5. Kunjungi keempat lokasi — Planet Lumut, Bulan Es, Stasiun Karang, Komet Emas — untuk menang.
6. Kartu menang menampilkan waktu, jumlah langkah/klik, dan kristal. Klik **Main Lagi** atau tekan **R** untuk mengulang. Tekan **M** atau tombol Suara untuk mematikan/menyalakan suara klik.

## HUD dan panel

- **Kristal Energi x/4** — jumlah kristal yang sudah dikumpulkan.
- **Lokasi x/4** — jumlah lokasi yang sudah dikunjungi.
- **Waktu** — timer sejak permainan dimulai, berhenti saat menang.
- **Langkah** — jumlah klik peta dan penekanan tombol gerak.
- **Komunikasi kapal** — pesan dan deskripsi lokasi terbaru, tampil di bilah atas peta dan di kotak di bawah peta.
- **Log Penemuan** — 5 baris terakhir terlihat di bawah peta; bilah di atas peta menampilkan 2 baris terakhir.

## Screenshot

Empat adegan di `shots.json` (file JPG dibuat dari mode `?shot=` di Chromium headless, 1280x720):

1. `1-start.jpg` — `?shot=start`: layar judul "Penjelajah Bintang Kecil" di atas peta bintang.
2. `2-play.jpg` — `?shot=play`: kapal di tengah peta, HUD menunjukkan 2 kristal.
3. `3-dialogue.jpg` — `?shot=dialogue`: log berisi 2 penemuan, kotak komunikasi menampilkan deskripsi Bulan Es.
4. `4-win.jpg` — `?shot=win`: kartu "Misi Selesai!" dengan waktu 01:23, 14 langkah, dan 4/4 kristal.

## Menjalankan secara lokal

```sh
cd game
python3 -m http.server 8000
# buka localhost:8000/index.html di browser
```

Atau dengan server Node yang disertakan:

```sh
node serve.ts
# buka http://localhost:8080
```

Game ini satu file (`game/index.html`), tanpa library, tanpa aset eksternal, tanpa fetch — dibuka langsung di browser pun bisa.

## Catatan teknis

- `vendor/makefun-game.ts` disalin dari kit bounty ini tanpa diubah (sha256 `dc671875…6129`).
- `main.ts` mengikuti pola kit starter (Node 22, standard library saja, `buildDossier`); jalankan dengan `MAKEFUN_OUTPUT_DIR=out node main.ts` untuk menghasilkan `out/dossier.json`.
- Simulasi logika 41/41 PASS dan screenshot 4/4 sudah diverifikasi — lihat `CHECKS.md`.

# CHECKS — Penjelajah Bintang Kecil (space exploration)

Hasil tes yang benar-benar dijalankan sendiri pada 2026-12-07 (WITA), setelah
perbaikan layout untuk bounty "Make the best space exploration game"
(`best-space-exploration-game-20261204-1200`, $175, deadline 20:00 WITA).
Alat: Node v24.22.1, Python 3.12.3, Chromium headless dari cache Playwright
(`~/.cache/ms-playwright/chromium-1148/chrome-linux/chrome`).

## Ringkasan

- **Simulasi logika Node: PASS 41, FAIL 0** (skrip game asli, stub DOM minimal)
- **Sintaks JS: PASS** (`node --check` pada skrip yang diekstrak dari `game/index.html`)
- **Cek statis: PASS** — `game/index.html` 0 `http://`, 0 `https://`, 0 `fetch(`
- **Server + curl: 4/4 PASS** — `index.html?shot=start|play|dialogue|win` semua HTTP 200
- **`main.ts`: PASS** — `MAKEFUN_OUTPUT_DIR=out node main.ts` exit 0,
  `out/dossier.json` terbentuk (schema `makefun/dossier/v1`, cover 0, 4 gambar JPEG)
- **Screenshot: 4/4** — 1280x720, 88–103 KiB per file (batas 256 KiB), diperiksa visual
- **Kit: 24/24 file cocok** dengan sha256 di `kit.json`
- **Vendor: TIDAK diubah** — `vendor/makefun-game.ts` sha256
  `dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129`,
  identik dengan `starter/vendor/makefun-game.ts` dari kit bounty ini

## 1. Ukuran file

| File | Ukuran |
|------|--------|
| `game/index.html` | 19.228 byte |
| `main.ts` | 9.966 byte |
| `README.md` | 4.736 byte |
| `shots.json` | 485 byte |
| `screenshots/1-start.jpg` | 103.246 byte |
| `screenshots/2-play.jpg` | 91.972 byte |
| `screenshots/3-dialogue.jpg` | 91.878 byte |
| `screenshots/4-win.jpg` | 88.448 byte |

## 2. Perbaikan dari versi stok (dilakukan 2026-12-07 sore, sebelum submit)

Stok awal (`~/workspace/makefun-stock/stock-exploration/`, 73/73 tes) punya tiga
cacat tampilan yang terlihat di screenshot pertama:

1. **Peta 1280x720 meluap di viewport 1280x720** — planet bawah (Stasiun Karang,
   Komet Emas) terpotong di tepi bawah, dan panel Log Penemuan + kotak Komunikasi
   kapal ada di bawah lipatan sehingga tidak pernah terlihat di screenshot.
   Perbaikan: kanvas jadi 1280x560, planet dipindah (Lumut 230,150; Bulan Es
   1030,145; Stasiun Karang 300,375; Komet Emas 1010,370), kapal awal (640,280),
   `.stage` tinggi eksplisit 550px.
2. **Nama planet tidak terbaca** — digambar warna `#0f172a` (hampir hitam) di atas
   latar gelap. Perbaikan: nama jadi `#f1f5f9` tebal, status jadi `#94a3b8`.
3. **Mode `?shot=dialogue` duplikat `?shot=play`** — tidak ada dialog yang
   terlihat. Perbaikan: panel `.stagebar` di atas peta (Komunikasi kapal + 2
   baris Log terakhir, sinkron lewat `setDialogue`/`renderLog`), sehingga
   `3-dialogue.jpg` benar-benar menampilkan deskripsi lokasi + log.

Catatan: `main.ts` versi stok memakai API Deno (`Deno.mkdir` dst) sehingga tidak
akan jalan di runtime Node 22 bounty ini. File ini ditulis ulang mengikuti pola
`main.ts` dari kit starter (Node, `node:fs`, `buildDossier`), hanya komentar
kepala yang disesuaikan ke game ini. Blok `dossierRefusals`/`refusalReport`
identik dengan kit.

Catatan 2: panel `.stagebar` sempat dipasang di bawah peta (`bottom:10px`) tapi
tidak ter-render di screenshot 1280x720 (muncul normal di 1280x1000) — quirk
render headless Chromium. Dipindah ke atas peta (`top:10px`); terverifikasi
muncul di screenshot 720 (311 piksel teks terang di 2-play dan 3-dialogue).

## 3. Simulasi logika (Node, skrip game asli, `/tmp/sim-space.mjs`)

Skrip `<script>` game dievaluasi langsung di Node dengan stub DOM minimal
(canvas/context, `document.getElementById`, `requestAnimationFrame` no-op,
`location.search` sesuai mode). Kode yang diuji adalah kode game itu sendiri,
lewat `window.__gameTest`.

| Skenario | PASS | FAIL |
|----------|------|------|
| Tanpa `?shot=` (helper, 4 planet, kunjungan ulang, menang, reset) | 18 | 0 |
| `?shot=start` (layar judul, `__shotReady=true`) | 4 | 0 |
| `?shot=play` (2 kristal, 2 log, kapal di 640,280, stagebar berisi 2 penemuan) | 6 | 0 |
| `?shot=dialogue` (2 kristal, teks komunikasi berisi deskripsi Bulan Es) | 4 | 0 |
| `?shot=win` (4 kristal, 4 lokasi, `won=true`, waktu 01:23, langkah 14) | 7 | 0 |
| **Total** | **41** | **0** |

Asert yang tercakup di antaranya: `dist(0,0,3,4)=5`, `fmtTime(83000)=01:23`,
`fmtTime(0)=00:00`, `canVisit` benar di pusat planet dan salah di tengah peta
(640,280), kunjungan ulang mengembalikan `false` dan tidak menambah kristal,
dan keempat mode `?shot=` menandai `window.__shotReady = true`.

## 4. Screenshot (Chromium headless, 1280x720, dicek visual)

| File | Isi yang terlihat |
|------|-------------------|
| `1-start.jpg` | Kartu judul + tombol "Mulai Menjelajah", HUD 0/4, 2 planet |
| `2-play.jpg` | Kapal di tengah peta, HUD 2/4, stagebar komunikasi+log, 4 planet + label terbaca |
| `3-dialogue.jpg` | Sama dengan play + deskripsi Bulan Es di stagebar (kotak komunikasi) |
| `4-win.jpg` | Kartu "Misi Selesai!", Waktu 01:23, Langkah 14, Kristal 4/4, HUD 4/4 |

## 5. Yang jujur belum / catatan

- **Kit `bundle_sha256` di `kit.json` (`3792b3f2…`) tidak sama dengan sha256
  file `kit.tar.gz` yang diunduh (`4bd7a7ac…`)**, tapi ke-24 file hasil ekstrak
  semuanya cocok dengan sha256 masing-masing di `kit.json` (24/24), jadi isi
  kit terverifikasi utuh.
- **Repo GitHub + push + bundle + submit belum dilakukan di sesi ini** — butuh
  cloud browser Rocky (repo baru `penjelajah-bintang-kecil` di akun
  bagusmurahdigital) dan langkah submit via kit CLI. Lihat SUBMIT-CHECKLIST.md.
- Tidak ada playtest klik/keyboard manual di browser sungguhan; gerakan dan
  kunjungan diverifikasi lewat simulasi Node di atas dan render screenshot.
- `serve.ts` + komentar `main.ts` menyebut `http://localhost:8080` (server dev
  lokal saja); `game/index.html` sendiri 0 referensi `http(s)://` dan 0 `fetch(`.

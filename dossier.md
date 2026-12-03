# Dossier — Sunset Sprint: Sirkuit Senja

**Bounty:** Make the best racing game — https://make.fun/bounty/best-racing-game-20261202-2000
**Hadiah:** $100 USDC total (juara 1 $20, 50 tempat dibayar)
**Deadline entri:** Jumat, 4 Desember 2026, 03.00 WIB (Thu, Dec 3, 2026, 20:00 UTC)
**Entri:** game balap orisinal, satu file HTML, tanpa jaringan.

## Game-nya

**Sunset Sprint** adalah balapan top-down orisinal di "Sirkuit Senja": trek aspal
berbentuk loop dengan 12 tikungan yang dihaluskan (spline Catmull-Rom), dikelilingi
rumput, pohon, dan tribun. Kamu membalap melawan 3 rival AI (Vega, Milo, Kira)
sebanyak 3 lap. Garis finis kotak-kotak terlihat jelas dari screenshot mana pun.

## Cara main

| Tombol | Aksi |
|---|---|
| ↑ / W | Gas |
| ↓ / S | Rem / mundur |
| ← → / A D | Belok |
| Spasi | Boost (meter terbatas, isi ulang otomatis) |
| P / Esc | Jeda |
| R | Ulangi balapan |
| M | Suara hidup/mati |
| Enter / klik tombol | Mulai |

Tombol sentuh di layar juga tersedia untuk mouse/pointer.
Buka `index.html` (atau `game/index.html`) langsung di desktop Chrome — tidak
butuh server dan tidak butuh internet.

## Kenapa seru

- **Trek yang terbaca sekilas:** aspal gelap dengan garis tengah kuning
  putus-putus, tepi putih, dan garis finis kotak-kotak — trek, mobil, lap,
  kecepatan, dan finis semuanya terlihat dalam satu screenshot.
- **Fisika arcade yang terasa:** akselerasi, pengereman, selip di tikungan
  (partikel asap), dan rumput yang benar-benar memperlambat mobil kalau
  keluar trek — jadi memotong jalan tidak menguntungkan.
- **Rival yang hidup:** 3 AI mengikuti garis balap, melambat di tikungan,
  dan memakai rubber-band ringan supaya balapan tetap ketat sampai lap akhir.
- **Taruhan di setiap lap:** penghitung lap, posisi 1–4 live, waktu balapan,
  lap tercepat, meter boost, minimap trek, hitung mundur 3-2-1-GO, dan layar
  hasil dengan total waktu + lap tercepat.
- **Suara dari kode:** deru mesin (WebAudio oscillator mengikuti kecepatan),
  bunyi hitung mundur, dan denting saat melewati garis finis. Tanpa file audio.
- **Anti-curang sederhana:** lap hanya dihitung kalau semua 8 gerbang
  checkpoint dilewati berurutan — tidak bisa memotong trek untuk curi lap.

## Yang dipenuhi dari syarat bounty

- [x] Game lengkap, dimainkan dengan keyboard + mouse, di desktop browser
- [x] File statis, tanpa network request (semua CSS/JS/gambar/suara inline)
- [x] Trek yang dikenali dari satu screenshot, mobil di atasnya, penghitung
      lap, pembacaan kecepatan, garis finis yang bermakna
- [x] Ide, gambar, suara, dan nama orisinal — bukan salinan game komersial
- [x] `game/index.html` yang terbuka di desktop Chrome dan bisa dimainkan
- [x] `main.ts` (Node 22) — pola starter kit resmi: menyalin game/ + screenshots/ ke output dan menulis `dossier.json` via `buildDossier` dari `vendor/makefun-game.ts`; teruji jalan dan menghasilkan dossier.json 263 KiB
- [x] Lisensi MIT (`LICENSE`)

## Yang masih harus disiapkan pemilik sebelum submit (TIDAK dilakukan di sini)

1. **Screenshot 3 buah** (`screenshots/`): SUDAH ADA — 1-start.jpg (menu), 2-play.jpg, 3-race.jpg; render asli game di Chrome 158 headless, 1280x800 JPEG 59-62 KiB (batas 256 KiB).
2. **`vendor/makefun-game.ts`**: SUDAH ADA, sha256 sama persis dengan kit resmi.
3. **Repositori GitHub publik** milik pemilik (atau source bundle), dibuat
   setelah kompetisi dibuka, dengan `main.ts` di root + lisensi + game ini.
   Pemilik sudah punya akun GitHub.
4. **Transkrip agen** yang membangun entri ini (dibuat oleh kit CLI).
5. **Sign-in + wallet Solana** untuk submit dan klaim hadiah — pemilik
   berencana memakai alamat wallet FaucetPay sebagai payout wallet.
   **Tidak ada deposit/biaya masuk untuk bounty ini** — hadiah $100 USDC sudah
   terkunci di escrow make.fun di Solana; satu-satunya penyebutan "deposit" di
   syarat adalah deposit hadiah oleh sponsor, bukan dari peserta.

## File dalam folder ini

- `index.html` — game lengkap (file utama, buka langsung di browser)
- `game/index.html` — salinan identik untuk struktur `game/` yang diminta bounty
- `main.ts` — entrypoint build Node 22 (menyalin game ke output + manifest)
- `dossier.md` — file ini
- `README.md` — ringkasan + cara jalanin + cara submit
- `LICENSE` — MIT
- `screenshots/` — 1-start.jpg, 2-play.jpg, 3-race.jpg (render asli, terverifikasi)

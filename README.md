# Sunset Sprint — Sirkuit Senja

Entri untuk bounty make.fun **“Make the best racing game”**
(https://make.fun/bounty/best-racing-game-20261202-2000) — hadiah $100 USDC,
deadline Jumat, 4 Desember 2026, 03.00 WIB.

Game balap top-down orisinal: 3 lap di Sirkuit Senja melawan 3 rival AI.
Satu file HTML, tanpa jaringan, tanpa server.

## Cara main

Buka `index.html` (atau `game/index.html`) di desktop Chrome, klik
**Mulai Balapan**.

- **↑ / W** gas • **↓ / S** rem/mundur • **← → / A D** belok
- **Spasi** boost • **P** jeda • **R** ulangi • **M** suara
- Ada tombol sentuh di layar untuk mouse/pointer.

## Build (opsional, untuk entri)

```sh
node main.ts            # memakai ./out
MAKEFUN_OUTPUT_DIR=/output node main.ts
```

Menyalin game/ + screenshots/ ke output dan menulis `dossier.json` via `buildDossier` dari `vendor/makefun-game.ts` (pola starter kit resmi). Node 22.18+.

## Checklist submit (lihat dossier.md untuk detail)

- [x] Game lengkap + `main.ts` + lisensi MIT
- [x] 3 screenshot asli dari game yang berjalan di Chrome headless → `screenshots/` (1-start.jpg, 2-play.jpg, 3-race.jpg; 1280x800 JPEG, 59-62 KiB)
- [x] `vendor/makefun-game.ts` dari kit resmi make.fun (disalin tanpa diubah, sha256 cocok dengan kit)
- [ ] Repo GitHub publik milik pemilik + transkrip agen (kit CLI)
- [ ] Submit via akun pemilik (sign-in GitHub/Solana) — **tidak dilakukan di sini**

Tidak ada biaya masuk / deposit untuk bounty ini.

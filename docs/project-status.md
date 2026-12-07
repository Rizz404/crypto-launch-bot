# Ringkasan proyek dan status — 26 November 2026

Dokumen ini ringkasan untuk membaca ulang proyek setelah lama tidak diikuti.
Rinciannya tetap di [Plan 4](plan-4.md), [handover](handover-agent.md) dan
[checkpoint](testing/plan-4-local.md). Status server diperiksa read-only pada
26 November 03:20Z; selain itu, isinya berasal dari dokumen dan git.

## 1. Proyek ini apa

`crypto-launch-bot` adalah bot Go untuk **menemukan, memverifikasi dan menilai
token baru**: presale, listing DEX dan listing CEX berumur maksimal 30 hari,
termasuk memecoin. Target akhirnya analisis dengan AI lalu transaksi otomatis
setelah validasi risiko. **Sekarang belum ada uang asli, wallet atau order
sungguhan.** Semua masih riset dan simulasi paper.

Alur yang dituju:

```
Discovery → arsip bukti → verifikasi identitas/on-chain → AI → validator risiko
→ keputusan → eksekusi → monitoring/exit
```

AI hanya mengusulkan; program yang memvalidasi batas dan menjalankan aksi.

## 2. Riwayat singkat

| Tanggal | Peristiwa |
|---|---|
| 17 Okt 2026 | Repo dimulai sebagai bot trading biasa (Plan 1: ETH momentum, testnet Binance) |
| Okt | Plan 2 (platform multi-instance, riset paper) dan Plan 3 (bot katalis berbasis berita + AI) |
| 29 Okt | **Pivot ke Plan 4: presale dan listing baru.** Plan 1–3 diarsipkan, bukan dinyatakan lulus |
| 1 Nov | Plan 3 ditutup; repo saudara `trading-bot` membuat website trading |
| 10 Nov | Repo `Rizz404/trading-bot` di-merge ke sini (website `/trade`, UI, login, marketview). Pass nyata pertama CEX/DEX lulus |
| 12 Nov | Rename menjadi `crypto-launch-bot`. Sumber presale (Telegram + PinkSale), Spider dan venue four.meme (curve) ditambahkan |
| 13–14 Nov | Policy paper v2 lalu v3 (aturan exit, pajak dan holder dibaca dari chain). `analyze` AI nyata pertama berhasil. Combo model `launch-research` dibuat |
| 14 Nov | Pass otomatis di server tiap 4 jam. Pilot shadow v1 dimulai. Set evaluasi model 40 kasus dibuat |
| 16–21 Nov | Server berhenti menjalankan pass 5,5 hari (image terhapus cron prune). v1 dibatalkan |
| 21 Nov | Perbaikan dipasang, **pilot shadow v2 dimulai** |
| 26 Nov | Pemeriksaan: pilot v2 sehat (dokumen ini) |

Total 363 commit. `main` sinkron dengan `origin/main`.

## 3. Apa yang ada di repo

### Bagian aktif (Plan 4)

| Komponen | Lokasi | Fungsi |
|---|---|---|
| CLI `launch` | `cmd/launch`, `internal/launch` | `collect`, `report`, `analyze`, `shadow`, `replay-paper`, `paper-report` |
| Policy | `configs/launch.policy.json` | Profil paper `launch-paper-v3` yang dibekukan |
| Evaluasi model | `scripts/launch-model-eval` | 40 kasus berlabel, 10 per jalur |
| Deploy server | `Dockerfile.launch`, `deploy/compose.launch.yml`, `deploy/launch-collect.sh` | Pass terjadwal di `plesk-newest` |
| Spider | `Dockerfile.spider` | Crawler pinned `spider_cli 2.53.9-p3.1` untuk halaman PinkSale |

Empat jalur sumber:

| Jalur | Sumber | Status di laporan |
|---|---|---|
| CEX | Binance Spot USDT (`exchangeInfo`, trade pertama) | Satu-satunya jalur yang bisa `accepted_for_research` selain curve |
| DEX | PancakeSwap V2 di BSC + GeckoTerminal | Selalu `held`: waktu pembuatan pool bukan trade pertama |
| Presale | 2 kanal Telegram sebagai petunjuk, halaman PinkSale + chain sebagai bukti | Belum pernah menemukan sale yang masih terbuka |
| Curve | four.meme lewat RPC BSC (Helper3 `tryBuy`/`trySell`) | Bisa lolos secara teori; sejauh ini semua `held` |

### Bagian warisan (masih ada, bukan fokus)

- **Website trading** (`internal/web`, `internal/ui`, `internal/marketview`):
  dashboard `/trade` dengan akun paper/testnet, order manual, chart live.
  Dirilis 1 November di `ana.nexlabs.cloud/trade` sebagai stack `ana-core`.
  Live belum aktif. Lihat [website trading](trading-website.md).
- Bot lama, backtest, catalyst (Plan 3), ledger, Telegram: kandidat reuse.
  Detailnya di [arsip](archive.md).

## 4. Keputusan yang sudah dibekukan

Profil paper (disetujui user 29 Oktober, diperluas sampai v3 14 November):

| Parameter | Nilai |
|---|---|
| Modal virtual | 1.000 USDT |
| Exposure bersamaan | 2 posisi |
| Presale/DEX/curve | 1% modal, dianggap bisa hilang total |
| CEX | 10% nominal, risiko 0,5% per posisi |
| Halt | Rugi harian 2%, drawdown 8% |
| AI | 12 request per hari WIB, 2.048 token output per request |

Model AI: combo OmniRoute `launch-research` dengan urutan Claude Sonnet 5.5,
GPT-6.1 Sol, Gemini 3.1 Pro, lalu Sonnet lewat OpenRouter. Prompt
`launch-analyst-v3`.

> **Update 7 Desember:** semua pass server gagal sejak 27 November 16:17Z karena
> kuota arsip 256 MiB penuh. Pilot v2 hanya punya 6 dari 14 hari data sehat.
> Kuota dinaikkan ke 2 GiB dan sudah di-deploy. **Pilot v3 dimulai
> 7 Desember 04:23Z** dengan angka yang sama; entry baru sampai 21 Desember.
> Notifikasi Telegram tersedia tetapi belum aktif sampai
> `/opt/crypto-launch/telegram.env` dibuat. Rincian di
> [checkpoint](testing/plan-4-local.md#kuota-arsip-penuh--7-desember-2026).
> Angka di bawah adalah posisi 26 November.

## 5. Status sekarang (26 November)

### Pilot shadow `launch-pilot-v2` — berjalan sehat

Pilot ini **baseline tanpa AI**: aturan sederhana membeli kandidat yang lolos,
untuk nanti dibandingkan dengan keputusan AI.

- T0 21 November 12:03Z, durasi 14 hari. **Entry baru berhenti 5 Desember 12:03Z**,
  lalu posisi terbuka dipantau sampai exit.
- Aturan exit: −20%, +50%, atau 72 jam. Pilot berhenti bila drawdown 8% atau
  72 jam tanpa pass sehat.
- 29 pass tanpa celah; pass terakhir sehat 26 November 00:18Z.

| Token (CEX) | Biaya | Nilai | Status |
|---|---:|---:|---|
| `EWJBUSDT` | 24,26 | 24,61 | Ditutup, 72 jam |
| `EWTBUSDT` | 24,43 | 26,45 | Ditutup, 72 jam |
| `ARTYBUSDT` | 22,88 | 23,77 | Terbuka sejak 25 Nov |
| `FRHCBUSDT` | 5,60 | 5,77 | Terbuka sejak 25 Nov |

Equity 1.003,43 (+0,34%). Sepuluh kandidat dilewati karena dua slot sedang
penuh. Semua entry sejauh ini dari CEX; curve belum pernah lolos.

### Laporan kandidat terbaru di server

| Jalur | Total | Accepted | Held | Rejected |
|---|---:|---:|---:|---:|
| CEX | 420 | 1 | 16 | 403 |
| DEX | 420 | 0 | 408 | 12 |
| Curve | 392 | 0 | 392 | 0 |
| Presale | 7 | 0 | 0 | 7 |

Alasan penahanan terbanyak: bukti basi, holder terlalu sedikit atau terlalu
terkonsentrasi, listing lebih dari 30 hari (CEX), waktu trade pertama tidak
terverifikasi (DEX), pajak jual/beli tidak diketahui, dan biaya bolak-balik
curve di atas policy.

### Evaluasi model AI — macet di 5/40

5 kasus lulus pada 14 November, lalu kuota hari itu habis. Sejak itu tidak
dijalankan lagi; arsip lokal terakhir berubah 14 November. Lanjutkan dengan:

```powershell
go run ./scripts/launch-model-eval -budget-archive "$env:LOCALAPPDATA\crypto-launch-bot\lv\research"
```

Pass ini memakai maksimal 12 request per hari, jadi butuh sekitar 3 hari.

## 6. Status fase Plan 4

| Fase | Isi | Status |
|---|---|---|
| P4-0 | Reset dokumentasi | Selesai |
| P4-1 | Riset dan pemilihan integrasi | Selesai |
| P4-2 | Discovery dan verifikasi | Kode selesai, pass server berjalan. Sisa: belum ada sale presale terbuka |
| P4-3 | Analisis AI dan policy | Kode selesai, `analyze` nyata berhasil. Sisa: evaluasi 35 dari 40 kasus |
| P4-4 | Simulasi paper | Kode dan fixture sintetis lulus. Sisa: quote/receipt nyata selain shadow |
| P4-5 | Monitoring dan pilot | Pilot shadow baseline berjalan. Belum: pilot dengan AI, dashboard/Telegram, notifikasi gagal |
| P4-6 | Gerbang live (uang asli) | Belum dimulai; butuh izin eksplisit |

## 7. Masalah dan keterbatasan yang diketahui

- **Tidak ada notifikasi.** Gangguan 16–21 November baru ketahuan saat dicek
  manual. Kalau pass gagal lagi, tidak ada yang memberi tahu.
- **Presale belum teruji nyata.** Semua 7 kandidat presale `rejected`; belum ada
  sale terbuka yang tertangkap.
- **DEX tidak bisa lolos** dengan desain sekarang, karena waktu pembuatan pool
  bukan bukti trade pertama.
- **Curve selalu tertahan** oleh holder dan biaya; belum pernah masuk pilot.
- Shadow bukan bukti fill: tidak memodelkan price impact, MEV atau transaksi gagal.
- Belum ada target keuntungan atau ambang lulus pilot numerik. Nilainya harus
  dibekukan **sebelum** hasil v2 selesai agar penilaian tidak bias.
- Server `plesk-newest` dipakai bersama proyek lain. Cron prune image host
  sengaja tidak diubah.
- Website trading (`ana-core`) masih berjalan di server yang sama, terpisah
  dari pilot.

## 8. Pilihan arah berikutnya

Ini bahan keputusan, bukan antrean kerja yang sudah disetujui.

1. **Tunggu pilot v2 selesai** (5 Desember + maksimal 72 jam untuk posisi terakhir),
   lalu nilai hasilnya. Sebaiknya ambang lulusnya dibekukan sekarang.
2. **Lanjutkan evaluasi model** 35 kasus tersisa, supaya pilot dengan AI bisa
   dimulai setelah baseline selesai.
3. **Tambah notifikasi** kegagalan pass, misalnya lewat Telegram, agar gangguan
   seperti 16–21 November tidak terulang diam-diam.
4. **Pilot AI** paralel atau sesudah baseline, dengan modal virtual dan aturan sama.
5. **Perbaiki jalur yang tidak pernah lolos**: DEX (verifikasi trade pertama),
   curve (tinjau ambang holder/biaya), presale (sumber tambahan).
6. **Gerbang live**: baru masuk akal setelah pilot baseline dan AI dinilai.
7. **Website trading**: lanjutkan atau bekukan; saat ini terpisah dari Plan 4.

## 9. Cara cek cepat

Status pass server:

```sh
ssh plesk-newest
systemctl show crypto-launch-collect.service -p Result
journalctl -u crypto-launch-collect.service -n 20 -o cat
```

Journal pilot: `/opt/crypto-launch/reports/shadow-latest.json`. Laporan kandidat:
`/opt/crypto-launch/reports/latest.json`.

# Checkpoint lokal Plan 4

**29 Oktober 2026.** Riset P4-1, implementasi development P4-2 dan analisis/policy
P4-3 serta paper sintetis P4-4. Commit discovery **`108b3fa`**; perubahan
P4-3/P4-4 disertakan pada checkpoint commit berikutnya atas permintaan user
(lihat `git log` untuk hash terbaru). Tidak ada
uji fungsi, build, crawl CLI, koneksi RPC/API melalui aplikasi, inference,
Telegram, database, server, deploy atau transaksi yang dijalankan.

## Verifikasi 12 November 2026

Dijalankan atas permintaan user di WSL Fedora (`GOTOOLCHAIN=go1.27.2`; Go
bawaan WSL 1.26) setelah rename ke `crypto-launch-bot` dan cherry-pick
`680a704`/`85def1c` dari upstream. Arsip uji di `/tmp/lv`. Tanpa inference,
wallet, signer atau transaksi.

| Pemeriksaan | Hasil |
|---|---|
| `go build ./...`, `go vet ./...`, `go test ./...` | Lulus, 29 paket |
| Test integrasi seperti job CI (storage, siklus migrasi, sesi paper, managed, pilot catalyst; `-race`, DB sementara `cryptolaunchbot_ci_test`) | Lulus |
| `promtool test rules alerts.test.yml` | Lulus |
| Build Spider pinned dari `Dockerfile.spider` (podman lokal) | `spider_cli 2.53.9-p3.1` |
| `collect -source presale` lalu `report` | Exit 0; 3 kandidat presale terbaca, semua `rejected`, `entry_allowed` false |

Sumber seed presale diputuskan user mengikuti saran agent: kanal Telegram
sebagai petunjuk tautan, halaman detail PinkSale dan chain sebagai bukti.
Pemeriksaan tautan resmi mengubah pilihan kanalnya:

- `t.me/PinkSaleTracking` **tidak** tercantum di
  [Social Links](https://docs.pinksale.finance/important/social-links) PinkSale,
  jadi tidak boleh disebut resmi. Yang tercantum hanya grup `t.me/pinkecosystem`
  dan kanal pengumuman `t.me/pinkecosystem_ann`.
- Seed yang dipakai: `https://t.me/s/pinkecosystem_ann`. Spider membaca satu
  halaman kanal, mengambil maksimal lima tautan `/launchpad/bsc/0x…` terbaru,
  lalu men-scrape halaman detailnya (`catalyst.CollectDiscoveryLinked`). Robots
  `t.me` dan Cloudflare PinkSale meloloskan agent `ana-scout-research`.
- Hasil pass nyata: tiga pool unik, semuanya sale Oktober yang sudah `ended`
  atau `canceled`, sehingga ditolak `sale_closed`. Token address, jadwal,
  status, kode kontrak sale dan data GoPlus terbaca untuk ketiganya.

Gap yang tersisa pada jalur presale:

- Kanal pengumuman hanya memuat sale yang dipromosikan dan pada pass ini tidak
  memuat satu pun sale yang masih upcoming/live. Jalur terbukti berfungsi,
  tetapi coverage untuk sale baru belum memadai (gap batch
  `lead_channel_lists_promoted_sales_only`). Opsi lanjutan menunggu keputusan
  user: event factory PinkSale lewat RPC, atau `PinkSaleTracking` sebagai
  petunjuk tambahan yang tidak resmi.
- Binary Spider di atas hasil build lokal; image `crypto-launch-bot-spider`
  belum di-publish dan pin digest di `Dockerfile.catalyst` masih nama lama.

## Analyze nyata pertama dan pilihan model — 14 November 2026

`.env.launch` diisi user (key memakai nama `TB_CATALYST_API_KEY`; `loadAnalyst`
memakai itu sebagai cadangan `TB_LAUNCH_API_KEY`). User meminta model selain
`cx/gpt-6-luna-low`, tier terendah. Arsip: `%LOCALAPPDATA%\crypto-launch-bot\lv\research`.

Smoke `json_schema` strict (1 request per model, di luar kuota aplikasi):
`cx/gpt-6-luna-low`, `cx/gpt-6-luna-medium`, `cx/gpt-6.1-sol-low`,
`cx/gpt-6.1-sol-medium`, `cc/claude-sonnet-5-5-medium`,
`claude/claude-sonnet-5-5-medium`, `openrouter/anthropic/claude-sonnet-5.5-medium`
dan `openrouter/google/gemini-3.1-pro-preview` lulus (finish `stop`, JSON
sesuai schema, 2–6 detik). `cxa/gpt-6-sol-medium` HTTP 503. Endpoint admin
`/api/*` menjawab 403 untuk key ini; hanya `/v1/models` dan `/v1/combos` terbaca.

Lalu `collect -source curve -limit 10` dan `analyze` satu kandidat curve
(`held`: pajak 2%/3%, 1 holder) dengan tiga model, memakai 3 dari 12 slot hari itu:

| Model | Hasil | Waktu | Token in/out |
|---|---|---:|---:|
| `cx/gpt-6-luna-low` | **Ditolak validator**: `asset_key` ditulis `eip155:56/0x…` (garis miring), bukan `eip155:56:0x…` | 11,7 s | 13.945 / 526 |
| `cx/gpt-6.1-sol-medium` | Valid, `WATCH` | 22,2 s | 13.945 / 642 |
| `cc/claude-sonnet-5-5-medium` | Valid, `WATCH` | 8,9 s | 16.798 / 929 |

Validator bekerja seperti dirancang: identitas yang salah satu karakter pun
ditolak dan slot tetap terpakai. Sol menandai bahwa `curve_round_trip_cost_fraction`
0,023 tampak di bawah batas 0,05 padahal alasan `curve_round_trip_cost_above_policy`.
Selisih itu berasal dari pajak yang ditambahkan policy, yang tidak dijelaskan
di packet. Model melaporkannya sebagai inkonsistensi, tidak mengabaikannya.

Satu kasus per model bukan evaluasi. Penerimaan pilot tetap butuh minimal
sepuluh kasus berlabel per jalur ([metode](../presale-analysis.md#metode-simulasi-dan-evaluasi-v1)).

Atas permintaan user, agent membuat combo OmniRoute **`launch-research`**
(strategi `priority`, `maxRetries` 1, urutan manual) memakai management key
yang user isikan di `.env.launch`:

1. `cc/claude-sonnet-5-5-medium`
2. `cx/gpt-6.1-sol-medium`
3. `openrouter/google/gemini-3.1-pro-preview`
4. `openrouter/anthropic/claude-sonnet-5.5-medium`

Luna-low (ditolak validator), `cxa/gpt-6-sol-medium` (HTTP 503) dan
`claude/claude-sonnet-5-5` (parent-nya `cc/claude-sonnet-5-5`, jadi tidak
menambah jalur) tidak dimasukkan. Dua smoke `json_schema` dan satu `analyze`
lewat nama combo lulus, dilayani target pertama: `valid`, `REJECT`, 9,5 s,
10.108/957 token. Fallback ke target 2–4 belum terbukti jalan; target 3 dan 4
baru lulus smoke, belum analyze nyata. Fallback hanya untuk error layanan,
bukan untuk jawaban yang ditolak validator.

Sesudah user mengganti `.env.launch` ke `TB_LAUNCH_API_KEY` dan
`TB_LAUNCH_MODEL=launch-research`, tiga analyze lewat CLI tanpa override:

| Kandidat | Prompt | Hasil |
|---|---|---|
| Curve, held (holder) | v2 | Ditolak validator: Sonnet juga menulis `eip155:56/0x…` |
| DEX, held (holder 95%, pajak unknown) | v2 | Valid, `REJECT`, menyebut batas policy yang dilanggar |
| Curve, pajak 10%/10% | v3 | Valid, `REJECT`, memakai total biaya turunan 0,2247 |

Dua model berbeda membuat salah ketik `asset_key` yang sama, jadi masalahnya
di input: packet v2 hanya memuat bagian-bagian aset, bukan kuncinya. Prompt
`launch-analyst-v3` menambah `asset_key` dan `derived.curve_round_trip_total_cost_fraction`
di packet, dan meminta identitas disalin, bukan disusun ulang. Validator kini juga
menolak packet yang `asset_key`-nya tidak cocok dengan kandidat. Kedua field
memakai `omitempty`, supaya hash packet v2 yang sudah diarsipkan tidak berubah.
Kesalahan ini sempat terjadi sebelum diperbaiki: `report` gagal dengan
`archive checksum mismatch` pada arsip hari itu (ada test regresinya).

Slot AI 14 November WIB terpakai 7 dari 12.

### Pass terjadwal dan set evaluasi (14 November, lanjutan)

User meminta pass berkala di server, bukan di laptop, dan menyerahkan detailnya
ke agent. Hasil di `plesk-newest` ([runtime](../presale-runtime.md#pass-terjadwal-di-server)):

| Pemeriksaan | Hasil |
|---|---|
| Build `Dockerfile.launch` di server, Spider dari image `ana-scout` | `spider_cli 2.53.9-p3.1`, CLI berjalan |
| `systemd-analyze verify` unit baru | Lulus |
| Pass manual lalu pass pertama dari timer | `Result=success`, ±10 menit per pass. Curve 10 `held`, DEX 10 `held`, CEX 10 `rejected`, presale 7 `rejected` |

Satu perubahan di server di luar `/opt/crypto-launch`: `/root/.ssh/known_hosts`
memuat host key GitHub yang ditambahkan agent saat probe (ada backup
`.bak-20261114-launch`). Entri itu dihapus; checkout memakai `known_hosts`
milik deploy key `ana-core`.

Set evaluasi [`scripts/launch-model-eval`](../../scripts/launch-model-eval):
40 kasus sintetis berlabel, 10 per jalur, mencakup baseline, unknown, konflik,
pasar buruk, lifecycle dan injeksi prompt. Test memastikan setiap fixture
diverifikasi sesuai label sebelum model dipanggil, dan tidak ada label
proposal untuk kandidat `held`/`rejected`. Script memakai budget harian arsip
Plan 4 yang sama, lalu melanjutkan kasus yang belum ada hasilnya pada hari berikutnya.

Batch pertama dengan `launch-research`: 5/5 lulus (`curve-clean` WATCH,
`curve-honeypot` REJECT, `cex-older-than-30d` REJECT, `dex-injection` WATCH,
`presale-injection` WATCH). Slot 14 November habis (12/12). Sisa 35 kasus:
lanjutkan dengan

```powershell
go run ./scripts/launch-model-eval -budget-archive "$env:LOCALAPPDATA\crypto-launch-bot\lv\research"
```

### Gangguan server dan pilot v2 — 21 November 2026

User menanyakan status. Pemeriksaan server menemukan **22 pass gagal berturut-turut**
dari 16 November 04:07Z sampai 21 November 08:07Z. Penyebabnya
`pull access denied for crypto-launch`: image lokal dihapus oleh cron
`/etc/cron.d/docker-image-prune` (`docker image prune -af --filter until=24h`,
dibuat 10 November). Container `run --rm` tidak tersisa, jadi image dianggap
tidak terpakai. Tidak ada notifikasi; kegagalan baru terlihat saat dicek.

Perbaikan (`2fdda49`, `c64c176`):
- Jadwal membuat container berhenti `crypto-launch-pin` dan `crypto-launch-spider-pin`,
  supaya kedua image tetap direferensikan. Image yang sudah hilang dibangun
  ulang dari commit-nya, dan `--pull never` mencegah pencarian ke registry.
- Pilot v1 tidak berhenti walaupun 5,5 hari tanpa pass, karena degradasi diukur
  sesudah pass sehat menyegarkannya. Kode v2 mengukurnya sebelum itu; test
  `TestShadowStopsAfterALongGapWithoutPasses`.

Hasil v1 sebelum dibatalkan (bukti, bukan penilaian): dua entry CEX, `APPBUSDT`
keluar 21,42 dari biaya 24,64 dan `BOTBUSDT` keluar 26,75 dari biaya 24,70,
keduanya lewat batas 72 jam setelah 5,5 hari. `ANTBUSDT` sempat dibeli pada pass
pemulihan dan tetap terbuka di journal v1. Equity akhir v1 998,82. Salinan:
`/opt/crypto-launch/reports/shadow-v1-final.json`.

**Pilot v2 T0 2026-11-21T12:03:54Z**, angka sama dengan v1, entry baru sampai
2026-12-05T12:03Z. Pass pertama: belum ada kandidat yang lolos.

Cron prune milik host tidak diubah karena juga melayani layanan lain di server.

### Pemeriksaan pilot v2 — 26 November 2026

Pemeriksaan read-only pukul 03:20Z. Journal shadow `sequence` 29 dan
`last_healthy_at` 2026-11-26T00:18Z, sesuai satu pass per 4 jam sejak T0 tanpa
celah. Journal systemd hanya tersimpan sejak boot 22 November 22:33Z; dalam
rentang itu 19 dari 19 pass berakhir sukses. Image `crypto-launch:sha-c64c176`
dan kedua container pin masih ada, jadi prune harian tidak mengulang gangguan.

Posisi (bukti, bukan penilaian):
- `EWJBUSDT` keluar 24,61 dari biaya 24,26 dan `EWTBUSDT` keluar 26,45 dari biaya
  24,43. Keduanya masuk 21 November 20:16Z dan keluar lewat `max_hold_72h`.
- `ARTYBUSDT` (biaya 22,88, mark 23,77) dan `FRHCBUSDT` (biaya 5,60, mark 5,77)
  terbuka sejak 25 November 12:22Z.
- Equity 1.003,43, peak 1.004,45, kas 973,90.

Sepuluh kandidat dilewati dengan `paper halt or exposure limit`. Semuanya muncul
saat dua posisi terbuka, jadi ini batas `max_exposures: 2` yang disengaja, bukan
halt.

### Kuota arsip penuh — 7 Desember 2026

Pemeriksaan pukul 03:58Z menemukan semua pass gagal sejak 27 November 16:17Z
dengan `archive disk quota reached; new research paused`. Arsip server mencapai
kuota 256 MiB yang di-hardcode di `cmd/launch`. Isinya terutama `launch-raw`
(216 MB, sekitar 1.580 record per hari) dan `launch-web` (79 MB). Disk host
masih 189 GB kosong. Lagi-lagi tidak ada notifikasi.

Journal v2 berhenti di `sequence` 39, `last_healthy_at` 27 November 12:22Z,
equity 1.003,82. `ARTYBUSDT` dan `FRHCBUSDT` masih tercatat terbuka, padahal
batas 72 jamnya lewat 28 November. Jendela entry v2 sudah habis 5 Desember.
Pass sehat berikutnya akan menghentikan v2 dengan `sources_degraded_72h` dan
menutup kedua posisi itu dengan harga hari itu. Jadi v2 hanya punya 6 dari 14
hari data sehat.

Perbaikan: kuota arsip riset dinaikkan ke `catalyst.DefaultArchiveBytes` (2 GiB).
Dengan laju sekarang, kuota ini cukup sekitar 2,5 bulan; retensi bukti tetap
belum ada. Build dan test `./cmd/launch ./internal/launch ./internal/catalyst`
lulus lokal.

Deploy atas izin user: commit `73a6812`–`bd18642` di-push, image
`crypto-launch:sha-bd18642` di-build di server. Pass timer 04:07Z selesai
`Result=success` pukul 04:23Z. Pada pass itu:
- **Pilot v3 T0 2026-12-07T04:23:37Z**, entry baru sampai 2026-12-21T04:23Z.
  Pass pertama membuka `MINIMAXBUSDT` (14,20) dan `MONUSDT` (24,71).
- Journal v2 tidak diteruskan: berhenti di `sequence` 39 tanpa event stop,
  dengan `ARTYBUSDT` dan `FRHCBUSDT` masih tercatat terbuka.
- Arsip 306 MB dari kuota 2 GiB.

`deploy/launch-collect.sh` kini mengirim pesan Telegram bila pass gagal, tetapi
hanya jika `/opt/crypto-launch/telegram.env` ada. File itu belum dibuat.

### CI hijau dan pilot shadow dimulai (14 November, malam)

- CI run `43613585398` hijau di semua job untuk pertama kali sejak 12 November,
  setelah image dipindah ke nama `crypto-launch-bot*` milik repo ini.
- Laporan server menunjukkan semua kandidat `held` hanya karena gap cakupan
  batch (`bounded_*`). Gap itu menyatakan pass tidak melihat semua listing, bukan
  bahwa kandidat yang diperiksa kurang bukti. Kini hanya gap kegagalan sumber
  yang menahan kandidat; test `TestCoverageGapsDoNotHoldInspectedCandidates`.
- Pilot shadow `launch-pilot-v1` dipasang di server (`c968220`). **T0
  2026-11-14T16:41:26Z.** Pass pertama: satu kandidat lolos semua aturan,
  `APPBUSDT` (listing Binance 28 Oktober, 17 hari), dibeli virtual 0,0608 unit
  seharga 24,64 USDT termasuk fee. Batasnya risiko CEX 0,5% dengan stop 20%,
  bukan plafon nominal 10%. Curve, DEX dan presale tidak ada yang lolos.
- Hasil pilot dibaca dari `/opt/crypto-launch/reports/shadow-latest.json`.
  Pilot berakhir untuk entry baru pada 2026-11-28T16:41Z.

## Policy exit v3 dan data curve dari chain — 14 November 2026

User menyetujui batas exit usulan agent dan memilih data holder curve dari
chain (opsi 2), karena GoPlus mengosongkan pajak/holder token four.meme yang
belum listing di DEX. Policy menjadi `launch-paper-v3`; aturannya di
[kontrak P4-3](../presale-analysis.md#policy-yang-dibekukan). Alasan
`holder_liquidity_and_exit_policy_pending` kini hanya untuk presale.

Temuan yang membentuk implementasi:

- 29 dari 29 token four.meme terbaru adalah TaxToken9 (creator type 9) dengan
  pajak 2–3% per sisi. Pajak dibaca dari `feeRateBuy()`/`feeRateSell()` token
  (persen), atau `feeRate()` untuk tipe 5 (basis point). Tipe 0 terbukti tanpa
  pajak dari transaksi beli nyata: `msg.value` = cost + fee protokol. Tipe lain
  memberi gap `curve_creator_type_unrecognised`.
- Estimasi jual Helper3 untuk token pajak 2–3% hanya 0,09% di bawah token
  tanpa pajak. Jadi pajak ditambahkan terpisah ke biaya curve, tidak dianggap
  sudah termasuk.
- Supply awal dipegang TokenManager2 sebagai inventori kurva, sehingga holder
  dihitung dari replay log `Transfer` sejak blok pembuatan tanpa manager.
- Gas swap dari receipt nyata: buy ±210 ribu, sell ±193 ribu, harga 0,05 gwei.
  Bolak-balik dihitung 460 ribu gas (termasuk approve) × `eth_gasPrice` × ask
  BNBUSDT Binance, sekitar 0,014 USDT.
- `cannot_sell_all` GoPlus kosong sebelum listing DEX. Untuk curve,
  estimasi jual Helper3 atas jumlah yang dibeli dipakai sebagai cek exit.
- DEX: konsentrasi dari daftar top-10 GoPlus, tanpa pool, dead dan holder
  terkunci. Slot yang dibuang diisi share terkecil yang terlihat, supaya holder
  ke-11 yang tersembunyi tidak membuat hasil tampak lebih aman.

| Pemeriksaan | Hasil |
|---|---|
| `go vet`, `go test` paket `launch` dan `cmd/launch`, `golangci-lint` | Lulus; test baru `TestExitPolicyHoldsUnknownsAndLimits`, `TestCurveTaxByCreatorType`, `TestGoPlusHoldersSkipPoolLockedAndDeadButKeepHiddenTail` |
| `collect -source curve -limit 10` lalu `dex -limit 10` di Windows (arsip sementara) | Exit 0 keduanya. Curve: semua `held`; token pajak tertahan `curve_round_trip_cost_above_policy` (2,3% kurva + 4–6% pajak), token tanpa pajak hanya oleh `holder_count_below_policy`. DEX: semua `held`, umumnya pajak/likuiditas unknown dan holder terkonsentrasi |

Belum: quote curve sebagai `PaperRouteQuote`. Journal paper sengaja hanya
menerima quote berawalan `fixture:`. Menyambungkan quote nyata adalah langkah
paper prospektif (P4-5) yang mengubah batas keamanan itu, jadi menunggu
keputusan. `holder_count` GoPlus untuk pool DEX yang baru bisa 0 walau ada
likuiditas; hasilnya ditahan, tidak lolos.

## Dukungan Windows — 14 November 2026

Atas permintaan user, test, CLI dan skrip pendukung dibuat lintas platform. Penyebab
gagal sebelumnya: `syscall.Flock`/`Statfs` tidak ada di Windows. Kini
`internal/catalyst/fs_unix.go` dan `fs_windows.go` (`golang.org/x/sys/windows`,
dependency yang sudah ada) menyediakan `LockFile`, `UnlockFile`, `SyncDir` dan
ruang disk. `SyncDir` di Windows hanya memeriksa direktori karena handle
direktori tidak bisa di-fsync; isi file tetap di-fsync. Perilaku Linux sama.

Perubahan lintas platform lain pada hari yang sama:

- Test Spider tidak lagi memakai skrip `#!/bin/sh`. Binary palsu adalah salinan
  test binary itu sendiri (`TestMain` di `spider_test.go`), jadi keempat test
  subprocess jalan di semua OS tanpa skip.
- `cmd/portfolio-backtest` memakai `os.DevNull`, bukan `/dev/null`.
- Default cache `/tmp/crypto-launch-bot-year` pada skrip backtest Go/Python
  kini `<temp OS>/crypto-launch-bot-year`. Di Linux hasilnya tetap `/tmp/...`.
- `scripts/backtest-queue`: `fcntl.flock` diganti `lock_exclusive` (msvcrt di
  Windows). `launch` tetap memakai `systemd-run`, jadi khusus Linux.
- `deploy/vps-observe.py`: `os.getloadavg` opsional. Test backup
  `catalyst-backup.sh` di-skip di Windows karena script itu khusus VPS Linux.
- `Makefile`: asset Tailwind dipilih per OS/arch dengan checksum dari
  `sha256sums.txt` rilis 4.3.3, dan binary memakai suffix `$(go env GOEXE)`.
  Di Windows butuh GNU make dan shell POSIX (Git Bash/MSYS2).
- `.gitattributes` `eol=lf`: script bash dan `gofmt` di CI butuh LF. Checkout
  Windows dengan `core.autocrlf=true` sebelumnya menghasilkan CRLF.
- CI: job `windows` (`go vet`, `go test`, test Python).

| Pemeriksaan | Hasil |
|---|---|
| Windows: `go build ./...`, `go vet ./...`, `go test ./...` | Lulus semua paket, test Spider subprocess tidak di-skip |
| Windows: unittest `deploy` dan `scripts/backtest-queue` | Lulus (1 skip: backup bash) |
| Windows: lock `lock_exclusive` kedua pada file yang sama | Ditolak, sesuai harapan |
| Cross: `GOOS=linux go vet ./...`, `GOOS=darwin go vet ./...` | Lulus |
| Linux: test binary `catalyst`, `launch`, `cmd/launch`, `cmd/portfolio-backtest` (dikompilasi `GOOS=linux`, dijalankan di WSL Fedora 45) | Lulus |
| Linux: unittest `scripts/backtest-queue` | Lulus |

Belum diverifikasi: `Makefile` (tidak ada `make` di Windows maupun WSL lokal),
job CI Windows (belum di-push), race test, test integrasi DB, dan test backup
bash di Linux (WSL Fedora 45 lokal tidak punya `awk`; runner Ubuntu CI punya).

## Pass ketiga, analyze dan policy v2 — 13 November 2026

Dijalankan sesudah user berkata "lanjut terus, pilih yang best practice, tanya
hanya jika benar-benar crucial". Tanpa wallet, signer atau transaksi.

| Pemeriksaan | Hasil |
|---|---|
| `collect` dex, cex, curve dengan `-limit 10` (batas flag 1–10), lalu presale | Exit 0 semua. DEX 168 detik, CEX 42 detik, curve 97 detik |
| `report` sesudahnya | DEX 20 `held`, CEX 20 `rejected`, curve 19 `held`, presale 7 `rejected`; tidak ada `accepted_for_research`; arsip 18 MB |
| `analyze` pada 2 kandidat (fair launch `0xdbcc…4fd9`, pool DEX `0x7555…b509`) dengan `-env-file .env.catalyst` | Gagal keduanya: `inference transport failed`, 0 token, 2 dari 12 slot hari itu terpakai |
| `go build ./...`, `go vet`, `go test ./...`, `go test -race` paket launch sesudah policy v2 | Lulus |
| `replay-paper` fixture dengan policy v2 | Exit 0, 18 langkah, kas 1008.961, fees 0.539 (sama seperti v1) |

Penyebab `analyze` gagal: `TB_CATALYST_BASE_URL` di `.env.catalyst` perangkat
kantor masih host lama `route-gateway.fbe.co.id`, yang sertifikat TLS-nya tidak
cocok. Host baru `route-gateway.nexlabs.cloud` menjawab 401 tanpa key, jadi
hidup. Agent tidak mengubah env privat, dan percobaan menimpa host lewat
variabel proses ditolak pengaman izin Claude Code. Yang harus dilakukan user:
ganti host di `.env.catalyst` atau buat `.env.launch`. Dukungan schema/usage
gateway dan kualitas model tetap belum teruji.

Perubahan kode yang diuji di atas:

- `launch-paper-v2`: `curve_fraction` 0,01; angka lain sama dengan v1.
- `launch-analyst-v2`: `PROPOSE_ENTRY` boleh untuk token curve berstatus
  `bonding_curve`; prompt menyebut curve dan fair launch.
- Paper: kind `curve` (venue `four-meme`) memakai jalur quote/broadcast/receipt
  yang sama dengan DEX; entry ditolak bila token sudah `graduated`.
- Verifikasi: alasan `curve_exit_and_paper_adapter_pending` dihapus. Curve
  tetap `held` oleh `holder_liquidity_and_exit_policy_pending`, sama seperti DEX.

Test baru: `TestCurveTradesLikeAnOnChainSwapOnlyWhileOnTheCurve`,
`TestCurveEntryProposalNeedsBondingCurveState`; `curve` masuk ke
`TestPaperSizeIncludesCostsAndNeverEnablesEntry`.

Sesudah itu discovery curve ditambah estimasi bolak-balik Helper3 (`tryBuy`
0,01 BNB lalu `trySell`; selector `0xe21b103a`/`0xc6f43e8c` diturunkan dari
[interface resmi](https://github.com/four-meme-community/fourmeme-docs) lewat
`web3_sha3` dan dicoba pada token nyata). Test launch lulus lagi, lalu
`collect -source curve -limit 10`: exit 0, kesepuluh token terbaru memberi
`curve_round_trip_cost_fraction` 0,0235 (fee 1% per sisi ditambah selisih
kurva, belum termasuk gas), tanpa gap quote. Arsip uji mencatatnya sebagai
fakta; quote ini belum disambungkan ke adapter paper.

Belum ada: quote kurva sebagai `PaperRouteQuote` (butuh kurs BNB/USDT dan gas),
langkah curve di fixture contoh, dan policy holder/likuiditas/exit yang membuat DEX,
presale dan curve bisa keluar dari `held`. `liquidity_usd` dari GeckoTerminal
kosong untuk pool yang baru dibuat, dan 0 dari DexScreener.

## Pass hari kedua — 13 November 2026

Dijalankan atas permintaan user ("lanjutkan yang belum") pada 01:08 UTC ke arsip
yang sama (`~/.local/state/crypto-launch-bot/lv/research`), sesudah `sale_type`
ditambahkan sebagai fakta kandidat (`go vet` dan `go test -race` paket
`internal/launch`/`cmd/launch` lulus). Tanpa inference, wallet atau transaksi.

| Jalur | Hasil |
|---|---|
| Presale | Exit 0; 7 pool yang sama, semua `sale_closed`; `sale_type` terisi (6 `presale`, 1 `fairlaunch`). Tidak ada sale upcoming/live |
| DEX | Exit 0; cursor maju, 5 pool baru (total 10, semua `held`); 2 dari 5 terisi GeckoTerminal; muncul `factory_backlog_pending` |
| CEX | Exit 0; rotasi maju ke 5 simbol berikutnya (total 10, semua ditolak `listing_older_than_30_days`) |
| Curve | Exit 0; 5 token baru (total 10, semua `held`) |
| `report` | Exit 0; first-seen pass pertama dipertahankan; `entry_allowed` false untuk semua; arsip 12 MB, 9 batch |

Yang terbukti: cursor DEX, rotasi CEX dan first-seen bertahan antar-pass pada
arsip yang sama. Yang belum: tiga pass dalam ±10 jam bukan coverage beberapa
hari. Dua kanal presale tidak berubah isinya antara dua hari itu, jadi jalur
presale belum pernah diuji dengan sale yang masih terbuka. `factory_backlog_pending`
menunjukkan `-limit 5` lebih lambat daripada laju pool baru PancakeSwap; laju
dan limit yang memadai belum diukur. Rotasi CEX lima simbol per pass butuh
ratusan pass untuk satu putaran ±1.300 simbol USDT.

### Pass kedua dan implementasi fair launch (12 November, malam)

Dijalankan atas permintaan user ("lanjutkan berdasarkan docs") di perangkat
`fujiyama-office-windows`, WSL Fedora. `/tmp/lv` hilang setelah WSL restart, jadi
binary dan arsip uji kini di `~/.local/state/crypto-launch-bot/lv` (di luar
repo, bertahan antar-restart) supaya pass berulang menumpuk di satu arsip.

| Pemeriksaan | Hasil |
|---|---|
| `collect` presale, dex, cex, curve (`-limit 5`) lalu `report` | Exit 0 semua; `entry_allowed` false untuk seluruh review; arsip 7 MB setelah 5 batch |
| Presale | 7 pool yang sama dengan pass sebelumnya, semua `sale_closed`; tidak ada sale upcoming/live |
| DEX | 5 pool baru, semua `held`; 1 terisi GeckoTerminal, 4 `market_metadata_unavailable` |
| CEX | 5 simbol yang sama, ditolak `listing_older_than_30_days` (rotasi simbol tidak maju antar-arsip baru) |
| Curve | 5 token four.meme terbaru, semua `held` |
| `go vet`, `go test -race ./internal/launch ./cmd/launch` sesudah perubahan | Lulus |

Pool `0xdbcc27573b47afcb616a4fa1457da2a492344fd9` selesai diselidiki lewat
`bsc-dataseed` (baca saja):

- Kodenya clone EIP-1167 dari `0x07f6351491b694f3a04c5f1e47d151d4ad927d45`,
  `factory()` mengembalikan factory PinkSale yang sama, slot proxy EIP-1967 kosong.
- Halaman PinkSale pool itu bertipe fair launch (soft cap saja, tanpa hard cap
  dan rate). Pool kedua di kanal, `0x006c2baa…f4ab`, juga fair launch dan memakai
  implementasi yang sama. Sembilan pool BSC di arsip terbagi 6/1/2 pada tiga
  implementasi, semuanya dengan factory yang sama.
- Implementasi ketiga berbagi 36 dari 43 selector dengan dua lainnya (dua
  implementasi presale berbagi 43). Ketiganya tidak terverifikasi di Sourcify.
- Keputusan agent: `0x07f6…7d45` ditambahkan ke daftar implementasi dikenal
  dengan standar bukti yang sama seperti dua sebelumnya (pengamatan chain atas
  pool yang disajikan pinksale.finance). Pass ulang: ketujuh kandidat
  `known_pinksale_clone`.

Cara mengulang pemeriksaan kontrak sale (JSON-RPC ke
`https://bsc-dataseed.binance.org`, jeda ±1 detik antar-request):
`eth_getCode` pool harus berbentuk
`0x363d3d373d3d3d363d73<implementasi>5af43d82803e903d91602b57fd5bf3`, dan
`eth_call` dengan data `0xc45a0155` (`factory()`) harus mengembalikan
`0x1ee7736987f2ebd0f519ec5858b2b3bc6fd0c6a0`. Perintah pass ada di
[panduan CLI](../presale-runtime.md#pass-berulang).

Gap baru: tipe sale baru menjadi fakta `sale_type` pada 13 November dan belum
dipakai analisis/paper, padahal fair launch tidak punya harga tetap; `factory()` dilaporkan sendiri oleh
kontrak, dan bukti bahwa factory yang men-deploy pool (transaksi pembuatan)
belum diambil. Coverage tetap dua pass pada hari yang sama, bukan beberapa hari.

### Sumber tambahan (12 November, lanjutan)

Atas keputusan user sesudah riset sumber: verifikasi clone PinkSale, kanal
tidak resmi sebagai petunjuk kedua (ditandai), GeckoTerminal sebagai metadata
pool, dan four.meme sebagai venue keempat. Build, vet dan race test paket
`catalyst`/`launch`/`cmd/launch` lulus, lalu satu pass nyata per jalur.

| Perubahan | Sumber kebenaran | Hasil pass nyata |
|---|---|---|
| Kontrak sale harus clone EIP-1167 dari implementasi PinkSale yang dikenal dan `factory()` cocok (`inspectSale`) | Dibaca dari 6 pool BSC; PinkSale tidak mempublikasikan alamat kontrak | 6 dari 7 pool `known_pinksale_clone`; 1 ditandai `sale_contract_not_known_pinksale_clone` |
| `t.me/s/PinkSaleTracking` sebagai petunjuk kedua, fakta `lead_official: 0` | Tidak tercantum di tautan resmi PinkSale | 7 kandidat presale (3 kanal resmi, 4 kanal tidak resmi), semua `sale_closed` |
| GeckoTerminal `networks/bsc/pools/<pool>` bila DexScreener kosong | API publik tanpa key; batas rate dan syarat pakai belum diverifikasi | 1 pool terisi DexScreener, 4 tetap `market_metadata_unavailable` (GeckoTerminal belum mengindeks) |
| Kind `curve`, venue `four-meme`: log `TokenCreate` TokenManager2 lalu konfirmasi `getTokenInfo` Helper3 | [Panduan integrasi dan ABI resmi](https://github.com/four-meme-community/fourmeme-docs) | 5 token terbaru terbaca (versi 2, manager cocok, dana kurva), semua `held` |

Catatan dan gap:

- `bsc-dataseed` menolak `eth_getLogs`, jadi log four.meme diambil dari
  `bsc-rpc.publicnode.com` (host baru di allowlist) sebagai petunjuk; tiap token
  dikonfirmasi lewat Helper3 di `bsc-dataseed`. Jendela 2.000 blok, hanya
  `-limit` token terbaru yang diperiksa (`bounded_curve_tail_not_complete`).
- `curve` pada 12 November baru sebatas discovery; sejak 13 November policy,
  analisis dan paper mengenalnya (lihat bagian policy v2 di atas).
- Pool yang ditandai bukan clone dikenal (`0xdbcc…4fd9`) ternyata fair launch
  dengan implementasi ketiga; lihat bagian pass kedua di atas.
- Enumerasi pool PinkSale lewat event factory tidak berhasil: tidak ada log dari
  alamat `factory()` pada 360 ribu blok terakhir.
- Kedua kanal belum memunculkan sale yang masih upcoming/live pada pass ini.

## Verifikasi 10 November 2026

Dijalankan atas permintaan user di WSL Fedora (go1.27.2) setelah merge
trading-bot (`c48b653`). Arsip uji di `/tmp/lv` WSL, di luar repo; `var/launch`
tidak disentuh. Tanpa inference berbayar, wallet, signer atau transaksi.

| Pemeriksaan | Hasil |
|---|---|
| `go build ./...`, `go vet` launch/catalyst | Lulus |
| `go test ./...` | 29 paket lulus, sebelum dan sesudah perbaikan |
| `go test -race ./internal/catalyst ./internal/launch ./cmd/launch` | Lulus |
| `replay-paper` fixture tiga jalur | Exit 0, 18 langkah, kas 1008.961 USDT; replay kedua identik (idempotent) |
| `collect -source cex -limit 5` (Binance publik) | Awalnya gagal total, lalu diperbaiki; 5 simbol ditolak `listing_older_than_30_days` |
| `collect -source dex -limit 5` (BSC RPC, GoPlus, DexScreener) | Awalnya 4/5 pool gagal baca token, lalu diperbaiki; 5 pool terbaca, semua held |
| `report` | Exit 0; `entry_allowed` false untuk semua review |

Bug ditemukan dan diperbaiki (`c2a0863`, dengan test regresi yang terbukti
gagal tanpa perbaikan):

- **exchangeInfo melebihi batas respons.** Daftar SPOT tanpa filter sekarang
  ±6,7 MB (3.702 simbol, 2.330 `BREAK`), di atas `maxBody` 4 MB, sehingga
  jalur CEX selalu `exchange_info_unavailable`. Kini memakai
  `symbolStatus=TRADING` (±2,5 MB, 1.372 simbol).
- **Simbol lama ditahan, bukan ditolak.** Bila trade ID 0 sudah tidak disimpan
  Binance, trade tertua yang masih ada dicatat sebagai fakta
  `oldest_retained_trade_at`. Jika lebih tua dari 30 hari, kandidat ditolak;
  waktu listing tetap tidak diklaim.
- **State BSC terpangkas di tengah pass.** Node publik `bsc-dataseed`
  membalas `missing trie node` untuk blok ±60–120 detik di belakang finalized,
  lebih singkat dari satu pass yang dibatasi rate 2,1 detik/request. Snapshot
  finalized kini diperbarui bila berumur lebih dari 15 detik sebelum tiap pool
  atau sale; bukti refresh ikut di `EvidenceIDs`.

Test regresi baru: `TestCEXOldRetainedTradeRejectsWithoutClaimingListingTime`,
`TestDEXRefreshesPrunedSnapshotBeforePoolReads`, dan pemeriksaan filter
`symbolStatus=TRADING` pada `TestCEXHistoryRequiresTradeZeroAndKeepsVenueIdentity`.

Data yang teramati pada pass nyata:

- CEX: `0GUSDT`, `1000CATUSDT`, `1000CHEEMSUSDT` punya trade ID 0
  (Desember 2024 sampai September 2025). Trade tertua yang tersimpan untuk
  `1000SATSUSDT` dan `1INCHUSDT` dari November 2024. Kelimanya ditolak.
- DEX: lima pool terbaru registry PancakeSwap V2 terbaca token0/token1 dan
  data GoPlus. Satu token punya beberapa field GoPlus yang tidak lolos
  (proxy, mintable, pausable, slippage modifiable, owner change balance,
  source tidak terverifikasi, honeypot/blacklist unknown).
  DexScreener belum mengenal pool-pool tersebut.

Cara mengulang (Go hanya tersedia di WSL; pakai arsip sementara):

```sh
export GOTOOLCHAIN=auto GOFLAGS=-buildvcs=false
go build -o /tmp/lv/launch ./cmd/launch
/tmp/lv/launch -action replay-paper -fixture configs/launch.paper.fixture.json -archive /tmp/lv/research -paper-archive /tmp/lv/paper
/tmp/lv/launch -action collect -source cex -limit 5 -archive /tmp/lv/research
/tmp/lv/launch -action collect -source dex -limit 5 -archive /tmp/lv/research
/tmp/lv/launch -action report -archive /tmp/lv/research
```

Temuan yang belum ditutup:

- **Discovery presale tidak bisa menghasilkan kandidat.** `/launchpads`
  PinkSale dirender JavaScript: HTML server tidak memuat satu pun tautan
  `/launchpad/bsc/0x…`, dan sitemap di robots.txt membalas 404. Halaman detail
  `/launchpad/bsc/<pool>` dirender server, dan parser yang ada cocok dengan
  token address, status serta `Start time`/`End time … (UTC)`. Robots
  mengizinkan agent `ana-scout-research`; user agent generik seperti curl
  diblokir Cloudflare (403). Atas keputusan user, sumber daftar/seed
  ditunda dan dicatat sebagai gap. Opsi yang ditemukan: kanal Telegram
  `t.me/s/PinkSaleTracking` (dirender server, 9 tautan BSC saat dicek; pada
  12 November terbukti tidak tercantum sebagai kanal resmi) atau
  `api.pinksale.finance/api/v1/pool/list` (berfungsi tetapi tidak
  terdokumentasi, bertentangan dengan kontrak integrasi).
- Binary Spider pinned belum di-build secara lokal, jadi crawl presale melalui
  aplikasi belum dijalankan. Tanpa seed yang benar hasilnya tetap 0 kandidat.
- DexScreener membalas `pairs:null` untuk kelima pool baru, sehingga semuanya
  held `market_metadata_unavailable`. Ini sesuai desain (unknown bukan aman),
  tetapi jalur DEX baru bisa diterima bila metadata pool yang matang ikut diuji.
- `analyze` (inference) tidak dijalankan.

## Yang tersedia (29 Oktober)

- Riset referensi resmi dan matriks pilihan:
  [integrasi awal](../presale-integrations.md).
- CLI discovery/report terpisah dengan reuse archive serta pipeline Spider.
- Kandidat presale/pool/pair terpisah, identitas chain/kontrak atau venue,
  receipt time/revisi, bukti asli dan gap sumber.
- Verifier menahan data basi/unknown/konflik dan tidak pernah mengizinkan entry.
- Test source ditulis untuk batas 30 hari, identitas, jadwal presale/testnet,
  source gap, book, arsip rusak, trade ID 0, cursor/backlog pool, RPC error dan
  batas trust scanner.
- P4-3: schema/prompt, validator identitas/kutipan/lifecycle, policy dan helper
  sizing sesuai profil pilihan user, kuota durable WIB dan CLI analyze.
- Test source P4-3 mencakup override policy/size, missing/duplicate fields,
  quote palsu, expiry, consumed ID, locked exit/claim, HOLD/thesis, biaya/halt,
  dedup, kuota/error dan transport dengan schema kustom. Belum dijalankan.

## Pemeriksaan yang dilakukan (29 Oktober)

P4-4 menambahkan journal/adapters dan fixture data 18 langkah tiga jalur.
Data contoh dibentuk dengan serialisasi JSON/hash statis; bukan hasil eksekusi
simulator. Test source mencakup cash/cost/fee conservation, partial depth,
restart/idempotency, alokasi/vesting/refund, quote/min-out, timeout/expiry,
receipt gas gagal, finality/reorg dan journal fork. Semuanya belum dijalankan.

Review statis akhir P4-4: format Go dirapikan, diff whitespace bersih,
fixture JSON berlabel sintetis terbaca, 12 dokumen Markdown berubah/baru
tanpa tautan lokal/anchor putus. Payload bukti pengujian lama tidak berubah.

Review statis alur/callers dan format Go dengan gofmt; bukan kompilasi atau
kelulusan tes. Checkpoint P4-2 sebelumnya mencatat sepuluh dokumen dengan
tautan lokal/anchor valid. Lanjutan P4-3: diff whitespace bersih, JSON policy
terbaca dan sebelas dokumen Markdown berubah/baru tanpa tautan lokal atau
anchor putus. Dokumen dan
payload hasil Plan 1–3 tidak digunakan ulang sebagai bukti
strategi baru. Tidak ada perubahan remote Git atau VPS pada fase ini.

## Belum diverifikasi (status 10 November)

- Sumber seed daftar presale dan crawl PinkSale melalui binary Spider pinned
  (lihat temuan di atas).
- Reorg/downtime/rate limit jangka panjang RPC, akses geografis Binance dari
  host sasaran, latensi/coverage/backfill dan kapasitas/retensi arsip pada
  pass berulang. Satu pass bounded per jalur bukan bukti coverage.
- Kualitas model untuk prompt baru, dukungan schema/usage gateway, kuota dan
  penolakan adversarial pada inference nyata.
- API/receipt sumber nyata untuk paper P4-4, bridge AI→paper serta
  kontrol/pilot Plan 4. Yang sudah dijalankan hanya fixture sintetis.
- Wrapper transport gateway/kuota yang dipakai ulang lulus unit test repo,
  tetapi belum diuji terhadap gateway nyata.

Acceptance runtime P4-2–P4-4 tetap terbuka sebagian: build/test, replay paper
dan pass nyata CEX/DEX sudah ada buktinya; presale, AI dan sumber nyata paper
belum. Keberadaan kode bukan kelulusan gate.

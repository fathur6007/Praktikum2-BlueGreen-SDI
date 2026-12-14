# Praktikum Blue-Green Deployment dan Rollback (SDI)

| | |
|---|---|
| Nama | Fathur Rahman |
| NIM | 2314000027 |
| Mata kuliah | Software Deployment and Implementation (TI247010) |
| Dosen | Agus Barlianto, M.Kom |
| Institusi | Fakultas Teknologi Informasi, Perbanas Institute |
| Pengerjaan | Individu (tugas susulan) |

Repositori ini berisi starter `SDI_Starter_Blue_Green` dari dosen (`lab.py` dan `artifacts/`) beserta
log bukti hasil praktikum yang dijalankan di laptop Windows (PowerShell, Python 3.14).
README asli dari starter disimpan di [`README-starter.md`](README-starter.md).

## Apa yang disimulasikan

`lab.py run` menyalakan tiga server lokal dalam satu proses:

| Slot | Port | Artifact | Status awal |
|---|---|---|---|
| blue | 8101 | `sdi-1.0.0.zip` (sha256 `b2bdf533…9035`) | production |
| green | 8102 | `sdi-1.1.0.zip` (sha256 `dfd15c9e…5f54`), menambah `currency()` | staging |
| public (router) | 8100 | meneruskan ke slot yang aktif (`runtime/route.json`) | aktif = blue |

## Langkah dan hasil

| No | Langkah | Perintah | Hasil | Bukti |
|---|---|---|---|---|
| 0 | Cek artifact | `py -3 lab.py prepare`, `Get-FileHash` | prepare menolak menimpa ZIP (beda byte kompresi di Python 3.14), hash cocok | `bukti/01` |
| 1 | Baseline | `check --target public` | 4 PASS, slot blue, GATE PASS | `bukti/02` |
| 2 | Verifikasi green | `health --target green`, `check --target green` | v1.1.0, staging, GATE PASS | `bukti/03`, `bukti/04` |
| 3 | Switch tanpa approval | `switch green` | ditolak: Human approval missing | `bukti/05` |
| 3 | Switch dengan approval | `switch green --approve` | TRAFFIC -> green, post-switch PASS | `bukti/06`, `ss1` |
| 3 | Ukur | `measure` | 0 / 10 = 0 % | `bukti/07` |
| 4 | Fault runtime green | `fault on`, `check`, `measure` | GATE FAIL (status 200, fee 5000), 3 / 10 = 30 % | `bukti/08`–`10`, `ss2` |
| 5 | Rollback | `switch blue --approve`, `measure` | TRAFFIC -> blue, 0 / 10 = 0 % | `bukti/11`, `bukti/12`, `ss3` |
| 6 | Gate menolak green rusak | `switch green --approve` | GATE FAIL, Switch rejected | `bukti/13` |
| 6 | Perbaiki konfigurasi | `fault off`, `check --target green` | GATE PASS (pengguna tetap di blue) | `bukti/14`, `bukti/15`, `ss4` |

## Cara menjalankan ulang

```powershell
# Terminal A
py -3 lab.py run
# Terminal B
py -3 lab.py check --target public
```

Folder `runtime/` dibuat saat program berjalan dan tidak di-commit (`.gitignore`).
Repo ini tidak memuat secret apa pun.

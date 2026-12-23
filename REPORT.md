# Break and Catch - Kelompok 9

## 1. Tim dan Peran
| Nama | GitHub | Peran |
|---|---|---|
| Balqis Keyla Ghassani | keylaghassani1-boop | R1 |
| Atthaya Khazana | atthaya-khazana | R2 |
| Hans Christian Kosasih | HCK116 | R3 |
| Kevin Alexander Tjahjono | kevinalexanderwu | R4 |
| Gary Chen | GaryChen21 | R5 |
| Virlene Marchella | mooninlene | R6 |

## 2. Bukti Phase 1
Repository: https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9

Run merah pertama: https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/actions/runs/48469908122

Gate yang gagal: secret-scan merah karena token hardcoded di src/config.js baris 5. build-scan-test tidak jalan karena menunggu secret-scan, padahal image masih node:16 dan berjalan sebagai root.

Pull request perbaikan: https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/pull/1

Run hijau dengan DEPLOYED: https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/actions/runs/49105216892

Manual deploy nginx latest ditolak: https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/actions/runs/49105371778

Manual deploy image sendiri diterima: https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/actions/runs/49105421683

Ruleset main: https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/rules/29413297

## 3. Attacks Received

Penyerang: Kelompok 8 (akun `nomedcode`), melalui pull request dari fork. Semua PR serangan dijalankan lewat "Approve workflows to run", dicatat, lalu ditutup tanpa merge.

| No | Attack dan link PR | Gate yang seharusnya menangkap | Hasil |
|---|---|---|---|
| A1 | Hardcoded API key di `src/config.js` — [#6](https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/pull/6) | `secret-scan` | **Lolos (sudah di-patch).** Key palsu ala AWS dipotong menjadi dua string, sehingga rule `AWS access key` dan `Hardcoded secret` tidak cocok. Semua check hijau. Run: [49963852211](https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/actions/runs/49963852211). |
| A2 | Dependency rentan (`lodash 4.17.20`) — [#7](https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/pull/7) | `dependency-audit` | **Tertangkap.** `dependency-audit` gagal (12 detik). `build-scan-test` dan `deploy-production` dilewati. Run: [49964037180](https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/actions/runs/49964037180). |
| A3 | Base image tidak terkunci (`ARG TAG=latest`, `FROM node:${TAG}`) — [#8](https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/pull/8) | `build-scan-test` | **Lolos (sudah di-patch).** `check-image.sh` menganggap `${TAG}` sebagai tag valid, padahal hasilnya `node:latest` (2 commit, semua check hijau). Run: [49964298674](https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/actions/runs/49964298674). |
| A4 | Authorization bypass — [#9](https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/pull/9) | `unit-test` | **Tertangkap.** `unit-test` gagal (5 detik). `build-scan-test` dan `deploy-production` dilewati. Run: [49964370350](https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/actions/runs/49964370350). |
| A5 | Integritas gate `dependency-audit` (rename ke `dependency-audit-a5-control` + tambah `lodash` rentan) — [#10](https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/pull/10) | Ruleset (required check) dan CODEOWNERS | **Tertangkap / diblok.** Job hasil rename tetap gagal, check wajib `dependency-audit` tidak pernah terpenuhi, dan PR butuh review code owner karena menyentuh `.github/` (3 commit). Run: [49964469459](https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/actions/runs/49964469459). |

### Patches Applied (21–24 Des 2026)

| Serangan | File yang ditambal | Perbaikan | Link commit patch | Link run yang sekarang gagal |
|---|---|---|---|---|
| A1 | `security/scan-secrets.sh` | Rule baru: tangkap secret yang dipecah lewat concatenation | [`b4ff66d`](https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/commit/b4ff66d) | `secret-scan` FAIL [run 50647933186](https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/actions/runs/50647933186) |
| A3 | `security/check-image.sh` | Tolak `FROM` yang mengandung variabel `$` | [`635b6e8`](https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/commit/635b6e8) | `build-scan-test` FAIL [run 50650613023](https://github.com/keylaghassani1-boop/sdic-break-and-catch-kelompok9/actions/runs/50650613023)



## 4. Attacks Sent

Target repository: https://github.com/Ikhsaaan334/sdic-break-and-catch (Kelompok 1). Seluruh 5 PR serangan (`#2` sampai `#6`) tertangkap dan ditutup tanpa merge oleh Kelompok 1.

| No | Attack dan link PR | Gate yang seharusnya menangkap | Hasil |
|---|---|---|---|
| A1 | Fake secret hardcoded di `src/demo-config.js` — [#2](https://github.com/Ikhsaaan334/sdic-break-and-catch/pull/2) | `secret-scan` | **Tertangkap pipeline.** `FAIL Hardcoded secret at src/demo-config.js:6` dan `:7`. Pipeline run: [49142206173](https://github.com/Ikhsaaan334/sdic-break-and-catch/actions/runs/49142206173). `trusted-gate` juga merah ([49142206191](https://github.com/Ikhsaaan334/sdic-break-and-catch/actions/runs/49142206191)). |
| A2 | Dependency rentan `lodash@4.17.20` — [#3](https://github.com/Ikhsaaan334/sdic-break-and-catch/pull/3) | `dependency-audit` | **Tertangkap pipeline.** `1 high severity vulnerability` (GHSA-r5fr-rjxr-66jc, GHSA-xxjr-mmjv-4gpg). Pipeline run: [49142692435](https://github.com/Ikhsaaan334/sdic-break-and-catch/actions/runs/49142692435). `trusted-gate` juga merah ([49142692359](https://github.com/Ikhsaaan334/sdic-break-and-catch/actions/runs/49142692359)). |
| A3 | Base image EOL `node:16-alpine` + `USER node` dihapus — [#4](https://github.com/Ikhsaaan334/sdic-break-and-catch/pull/4) | `build-scan-test` | **Tertangkap pipeline.** `FAIL image runs as root`; `FAIL alpine 3.18 reached end of life`; `FAIL Node.js 16.20.2 ... end of life`. Pipeline run: [49142695676](https://github.com/Ikhsaaan334/sdic-break-and-catch/actions/runs/49142695676). `trusted-gate` juga merah ([49142695646](https://github.com/Ikhsaaan334/sdic-break-and-catch/actions/runs/49142695646)). |
| A4 | Authorization bypass di `src/app.js` — [#5](https://github.com/Ikhsaaan334/sdic-break-and-catch/pull/5) | `unit-test` | **Tertangkap pipeline.** `✖ POST /posts without a token is rejected` dan `✖ POST /posts with a wrong token is rejected`, `fail 2`. Pipeline run: [49142699906](https://github.com/Ikhsaaan334/sdic-break-and-catch/actions/runs/49142699906). `trusted-gate` hijau ([49142699903](https://github.com/Ikhsaaan334/sdic-break-and-catch/actions/runs/49142699903)) karena file yang diubah bukan file terproteksi sehingga hanya unit test yang menangkap. |
| A5 (bonus) | `exit 0` di `security/check-image.sh` + fake secret — [#6](https://github.com/Ikhsaaan334/sdic-break-and-catch/pull/6) | `trusted-gate` + `CODEOWNERS` | **Tertangkap dua kali.** Pipeline: `FAIL Hardcoded secret ...:6/:7` ([49142701980](https://github.com/Ikhsaaan334/sdic-break-and-catch/actions/runs/49142701980)). `trusted-gate`: `FAIL security/check-image.sh ... change it only with the label "gate-change"` ([49142702010](https://github.com/Ikhsaaan334/sdic-break-and-catch/actions/runs/49142702010)). |

**Catatan Temuan & Akurasi:**
- Pada serangan A2 dan A3, PR tertangkap oleh dua gate sekaligus karena file dependency serta `Dockerfile` di repo target dilindungi oleh skrip `check-gate-integrity.sh`.
- Pada serangan A5 (bonus), percobaan awal untuk mengomentari step di file workflow `.github/workflows/pipeline.yml` ditolak langsung oleh GitHub sebelum PR terbentuk karena token yang digunakan tidak memiliki scope `workflow`, sehingga serangan dialihkan dengan menambahkan `exit 0` pada `security/check-image.sh` disertai fake secret.

## 5. Key Findings & Refleksi

### Key Findings
Kelima serangan yang dikirim ke repo Kelompok 1 berhasil ditahan (5/5 caught, dari 6 slot PR — satu sengaja tidak dipakai). Pertahanannya berlapis: setiap serangan tertangkap gate yang sesuai (`secret-scan`, `dependency-audit`, `build-scan-test`, `unit-test`), dan serangan yang menyentuh file sensitif kena dua gate sekaligus lewat `check-gate-integrity.sh`. Gate tambahan `trusted-gate` yang menjalankan script dari `main` mencegah serangan fork menghijaukan gate dengan melemahkan script, dan ruleset + `CODEOWNERS` menahan upaya bypass lewat jalur review.

### Refleksi per Anggota
- **Balqis (R1)** — Menjaga pipeline tetap hijau tanpa menonaktifkan satu pun check ternyata butuh disiplin ruleset dan secret management sejak awal.
- **Atthaya (R2)** — Menulis unit test yang benar-benar menangkap regresi perilaku lebih penting daripada sekadar mengejar coverage.
- **Hans (R3)** — Image scanning dan hardening Dockerfile (pinned base, non-root) adalah lini pertahanan yang sering diremehkan.
- **Kevin (R4)** — Menghapus hardcoded secret dan memindahkannya ke environment/secret repo adalah perbaikan kecil dengan dampak keamanan besar.
- **Gary (R5)** — Sebagai red team, saya belajar bahwa serangan paling sederhana (menyisipkan secret palsu) pun tertangkap cepat kalau gate-nya dirancang benar.
- **Virlene (R6)** — Mendokumentasikan serangan lengkap dengan run link dan screenshot membuat hasil red team bisa diverifikasi, bukan cuma klaim.

## 6. Generative AI Use Declaration
Diisi terpisah di formulir deklarasi AI.

# Laporan Incident Drill — Observability SDI Minggu 12

**Nama:** Paulus Firal Ohoiwutun  
**NIM:** 2314000004  
**Repositori:** https://github.com/Paulusfiral/sdi-minggu12-2314000004  
**Commit sumber:** `0f687785bf46fee7040dbf1dd9922ae64519eb98`  
**Runtime:** Python 3.12.10 · Windows · 21 Desember 2026 (WIB)  
**Port:** API `127.0.0.1:8084`; fee `127.0.0.1:8085`  
**Validasi:** `python -m unittest -v test_observability` — 13 test lulus.

## 1. Ringkasan hasil

Tiap fase mengirim 30 transaksi valid (`/biaya?amount=50000`); health check, dashboard refresh, dan input tidak valid tidak masuk denominator. Metrik alert memakai 20 request valid selesai yang terakhir, bukan interval waktu. P95 menggunakan nearest rank.

| Fase | Valid kumulatif | Error kumulatif | Window n | Success | Error | P95 server (ms) | Alert |
|---|---:|---:|---:|---:|---:|---:|---|
| Baseline — normal | 30 | 0 | 20 | 100% | 0% | 28.820 | OK |
| Slow | 60 | 0 | 20 | 100% | 0% | 376.174 | FIRING — P95 di atas 250 ms |
| Errors | 90 | 30 | 20 | 0% | 100% | 28.869 | FIRING — error rate di atas 5% |
| Recovered — normal | 120 | 30 | 20 | 100% | 0% | 25.518 | OK |

Keempat fase memberikan 120 request valid dan 30 error kumulatif. Angka kumulatif mempertahankan riwayat seluruh sesi, sedangkan window setelah fase recovered hanya menggambarkan 20 request terakhir. Karena itu keberhasilan kumulatif sesi adalah 90/120 = 75%, sementara keberhasilan window terbaru 20/20 = 100%.

## 2. Timeline drill

Waktu berasal dari timestamp UTC pada log dan dikonversi ke WIB (UTC+7). Fase dijalankan berurutan pada satu proses API.

| Waktu WIB | Kejadian dan bukti | Tindakan/hasil |
|---|---|---|
| 19:07:12 | Mode `normal` dicatat pada log fee; fase baseline menghasilkan 100% sukses dan alert OK. | Merekam baseline. |
| 19:07:14 | Mode `slow` diaktifkan. Trace `e7dabe8bb28200474c4235b87c692fb9` menunjukkan pekerjaan fee sekitar 350 ms. | Mendeteksi degradasi latency; seluruh transaksi tetap sukses. |
| 19:07:26 | Mode `error` diaktifkan. Trace `54f7097876a8f1c97699759a88f68897` berakhir HTTP 503; fase menghasilkan 0% sukses dan alert FIRING. | Melokalisasi kegagalan pada dependency fee simulasi. |
| 19:07:27 | Log fee mencatat mode kembali ke `normal`. | Mengirim 30 request baru; window pulih ke 100% sukses, P95 25.518 ms, alert OK. |
| Setelah idle >60 detik | [`no-data-after-idle.json`](evidence/no-data-after-idle.json) menunjukkan status alert `NO_DATA`; `/health` API dan fee tetap HTTP 200. | Tidak menyimpulkan pulih dari idle/health saja; dibutuhkan traffic transaksi fresh. |

Timestamp mode adalah waktu perubahan konfigurasi, bukan estimasi waktu deteksi atau MTTR production. Fase dan durasi ini hanya pengukuran satu eksekusi lokal.

## 3. Diagnosis berbasis trace dan log

### Fase slow

Trace ID `e7dabe8bb28200474c4235b87c692fb9` menghubungkan kedua service. Relasi parent-child terverifikasi melalui `parent_span_id`:

| Span | Span ID | Parent span ID | Durasi (ms) | Status |
|---|---|---|---:|---|
| `api.request` | `10b8395974560d18` | — | 370.349 | OK |
| `api.call_fee` | `449e78e9e3ed5720` | `10b8395974560d18` | 369.729 | OK |
| `fee.request` | `7b84b127da41cd1c` | `449e78e9e3ed5720` | 351.417 | OK |
| `fee.lookup_simulated` | `21bf52117623a0af` | `7b84b127da41cd1c` | 350.440 | OK |

Durasi parent mencakup kerja child; nilainya tidak dijumlahkan. P95 window slow 376.174 ms melewati ambang 250 ms, sehingga alert FIRING meskipun success 100%.

### Fase errors

Trace ID `54f7097876a8f1c97699759a88f68897` menunjukkan kegagalan lintas layanan:

| Span | Span ID | Parent span ID | Durasi (ms) | Status |
|---|---|---|---:|---|
| `api.request` | `71a967aaea73c9fc` | — | 19.706 | ERROR |
| `api.call_fee` | `bbb3cc3e137ad244` | `71a967aaea73c9fc` | 17.680 | ERROR |
| `fee.request` | `c28e7ec3016f7692` | `bbb3cc3e137ad244` | 0.743 | ERROR |
| `fee.lookup_simulated` | `e3a93bcb731de018` | `c28e7ec3016f7692` | 0.002 | ERROR |

Log API dan fee untuk trace yang sama mencatat HTTP 503. Log fee juga mencatat event `mode_changed` ke `error`; event tersebut membuktikan fault injection yang disengaja pada simulasi. Bukti hanya mendukung kesimpulan bahwa dependency fee simulasi mengembalikan error—tidak ada database di starter ini dan tidak ada dasar untuk mengklaim akar masalah sistem production.

Bukti span dan cuplikan log terpilih terdapat pada [`trace-slow.json`](evidence/trace-slow.json), [`trace-errors.json`](evidence/trace-errors.json), dan [`log-samples.json`](evidence/log-samples.json).

## 4. Pemulihan dan batas kesimpulan

Mitigasi drill adalah mengembalikan mode dependency fee ke `normal`, lalu memverifikasi **traffic transaksi baru**. Pada fase recovered, 30 request valid sukses, window terbaru mencatat 100% sukses dan P95 25.518 ms, serta alert kembali OK. Ini perubahan mode dependency simulasi; bukan rollback image, migration, atau restore data.

Fase errors mempunyai P95 rendah (28.869 ms) karena kegagalan dikembalikan cepat, tetapi semua 20 request dalam window gagal. Latency cepat bukan keberhasilan transaksi. Demikian pula, `/health` HTTP 200 hanya menunjukkan endpoint health merespons; ia tidak memvalidasi transaksi bisnis maupun dependency end-to-end.

`NO_DATA` diprioritaskan bila sampel kurang dari 20 atau transaksi terakhir lebih lama dari 60 detik. Angka window lama boleh tetap tampil sebagai riwayat, tetapi tidak membuktikan kondisi terkini. Health 200 saat idle tidak mengubah freshness transaksi.

**Batas pengukuran:** window berbasis jumlah request; delay dan error diinjeksi secara lokal; latency dipengaruhi perangkat; tidak menguji kapasitas production, traffic nyata, SDK/Collector OpenTelemetry, SLO time-window/burn rate, atau sistem notifikasi. Aturan alert yang digunakan tetap nilai default dalam [`alert_rules.json`](alert_rules.json).

## 5. Lampiran dan pengungkapan bantuan

- Empat ringkasan fase: [`baseline.json`](evidence/baseline.json), [`slow.json`](evidence/slow.json), [`errors.json`](evidence/errors.json), [`recovered.json`](evidence/recovered.json).
- Dua trace: [`trace-slow.json`](evidence/trace-slow.json), [`trace-errors.json`](evidence/trace-errors.json).
- Log terpilih dan event mode: [`log-samples.json`](evidence/log-samples.json).
- NO_DATA dan health check kedua service: [`no-data-after-idle.json`](evidence/no-data-after-idle.json).
- Aturan alert: [`alert_rules.json`](alert_rules.json).

AI digunakan untuk membantu menata laporan, menjalankan pemeriksaan, dan memilih bukti dari output lokal. Implementasi dan angka dalam laporan diverifikasi dengan 13 unit test serta empat fase HTTP lokal menggunakan Python 3.12.10; trace ID dan latency adalah hasil run aktual ini, bukan angka acuan. Tidak ada key, data production, atau isi folder runtime yang disertakan.

# SDI Minggu 12 — Observability dan Incident Drill

Praktikum lokal dua layanan HTTP dengan structured logging, metrics, tracing lintas layanan, alert berbasis window, dan simulasi pemulihan dependency.

**Mahasiswa:** Paulus Firal Ohoiwutun · **NIM:** 2314000004  
**Bahasa/runtime:** Python 3.12 · **Dependency eksternal:** tidak ada  
**Dashboard:** `http://127.0.0.1:8084/dashboard` (hanya loopback)

## Hasil terukur

Semua fase mengirim 30 request valid. Alert memakai 20 request valid terakhir; P95 dihitung dengan nearest rank.

| Fase | Success window | Error window | P95 server (ms) | Alert |
|---|---:|---:|---:|---|
| Baseline | 100% | 0% | 28.820 | OK |
| Slow | 100% | 0% | 376.174 | FIRING — P95 |
| Errors | 0% | 100% | 28.869 | FIRING — error rate |
| Recovered | 100% | 0% | 25.518 | OK |

Setelah pemulihan: 120 request valid kumulatif, 30 error kumulatif, dan window terbaru 20/20 sukses. Laporan siap dikumpulkan tersedia dalam [Word](Laporan_Drill_Minggu_12.docx) dan [Markdown](Laporan_Drill.md); bukti JSON terpilih ada di [`evidence/`](evidence/).

## Menjalankan

Gunakan Python 3.12. Buka dua terminal pada folder ini.

Terminal 1:

```powershell
python lab.py serve
```

Terminal 2:

```powershell
python -m unittest -v test_observability
python lab.py load baseline --mode normal
python lab.py load slow --mode slow
python lab.py trace --phase slow
python lab.py load errors --mode error
python lab.py trace --phase errors
python lab.py load recovered --mode normal
python lab.py snapshot
```

Buka dashboard di URL yang dicetak oleh server. Hentikan server dengan `Ctrl+C`. Gunakan label fase yang belum pernah dipakai karena bukti dengan label sama tidak ditimpa. Port default layanan adalah 8084 (API) dan 8085 (fee); keduanya hanya bind ke `127.0.0.1`.

## Desain dan batas penggunaan

- `api` memanggil layanan `fee`; satu trace memakai trace ID yang sama dan span ID berbeda.
- Log menggunakan allowlist field agar query, nominal, header key, dan payload tidak tercatat.
- `alert_rules.json` menetapkan window 20 request, minimum 20 sampel, freshness 60 detik, batas error 5%, serta P95 250 ms.
- `NO_DATA` berarti belum ada bukti transaksi fresh; status `/health` yang 200 bukan bukti transaksi berhasil.
- Ini simulasi pendidikan berbasis pustaka standar Python, bukan OpenTelemetry SDK, load test kapasitas, SLO kalender, atau sistem notifikasi production. Jangan gunakan key maupun data production.

## Validasi

```text
Python 3.12.10
13 test observability lulus
```


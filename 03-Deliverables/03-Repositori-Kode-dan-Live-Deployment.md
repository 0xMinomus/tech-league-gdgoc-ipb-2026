---
title: Ketentuan Repositori Kode dan Live Deployment
category: deliverables
source: Guidebook Software Development · Tech League GDGoC IPB 2026/27
pages: 17, 21
tags:
  - deliverables
  - repositori
  - readme
  - deployment
  - preliminary
updated: 2026-12-21
---

# Ketentuan Repositori Kode dan Live Deployment

> **Sumber:** [[software-development (1).pdf]] — hal. 17 (utama) dan hal. 21 (ketersediaan & pembekuan).

Seluruh tim wajib menyediakan kode sumber dan aplikasi yang telah di-*deploy* untuk ditinjau dan diuji secara mandiri (*smoke test*) oleh dewan juri pada Tahap Preliminary.

## 1. Repositori Kode (GitHub / GitLab)

1. Repositori wajib berstatus **publik** (*public repository*) agar dapat ditinjau dewan juri tanpa kendala otorisasi.
2. Repositori wajib memuat berkas `README.md` yang mencakup **9 komponen wajib**:
   1. `project header`
   2. `key features`
   3. `tech stack`
   4. `system prerequisites`
   5. `environment variables`
   6. `getting started`
   7. `usage example`
   8. `demo credentials`
   9. `license & acknowledgments`

## 2. Aplikasi Berjalan (*Live Deployment*)

1. Tautan atau berkas rilis aplikasi wajib **aktif dan dapat diakses tanpa hambatan otorisasi** hingga akhir masa Voting Juara Favorit (**19 Januari 2027 pukul 23.59 WIB**), termasuk setelah Tahap Final (17 Januari 2027), disertai akun demo bila diperlukan.
2. Setelah 19 Januari 2027, tim diimbau menjaga ketersediaan aplikasi untuk keperluan eksibisi atau demonstrasi seremonial pada Awarding (**30 Januari 2027**).
3. **Bentuk bukti deployment per jenis platform:**
   - **Aplikasi web:** URL aktif (contoh yang disebut guidebook: Vercel, Railway, Render, Cloud Run, atau sejenis) yang dapat diakses tanpa login atau disertai akun demo.
   - **Aplikasi ponsel (Android):** Tautan GitHub Release berisi berkas `.apk` disertai instruksi instalasi pada `README`.
   - **Aplikasi ponsel (iOS):** Tautan TestFlight atau GitHub Release berisi berkas `.ipa` disertai instruksi instalasi.
   - **Aplikasi desktop:** Tautan GitHub Release berisi installer (`.exe`, `.dmg`, atau `.AppImage`) disertai instruksi instalasi per sistem operasi.

## 3. Format Pengumpulan

| Butir | Ketentuan |
| --- | --- |
| **Tautan repositori kode** | URL repositori publik GitHub / GitLab |
| **Tautan aplikasi berjalan** | URL *live deployment* atau halaman rilis aplikasi |
| **Masa aktif tautan** | Minimal hingga **19 Januari 2027 pukul 23.59 WIB** |

## Catatan Pembekuan Pasca-Deadline (hal. 21)

Setelah **6 Januari 2027 pukul 23.59 WIB**, kode sumber, arsitektur sistem, dan fitur inti tidak boleh diubah. Perawatan sistem yang diperbolehkan dijelaskan pada [[07-Tahap-Final-Pitch-Deck-dan-Live-Demo]].

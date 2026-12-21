---
title: Ketentuan Karya Tahap Final (Pitch Deck & Live Demo)
category: deliverables
source: Guidebook Software Development · Tech League GDGoC IPB 2026/27
pages: 8-9, 21-22
tags:
  - deliverables
  - final
  - pitch-deck
  - live-demo
  - code-freeze
updated: 2026-12-21
---

# Ketentuan Karya Tahap Final (Pitch Deck & Live Demo)

> **Sumber:** [[software-development (1).pdf]] — hal. 21–22 (utama) dan hal. 8–9.

Pada Tahap Final, 5 tim finalis mengumpulkan Pitch Deck serta melakukan pemaparan materi dan demonstrasi langsung (*live demo*) di hadapan dewan juri melalui Zoom pada **17 Januari 2027**.

## 1. Pembekuan Karya & Perawatan Sistem yang Diperbolehkan (hal. 21)

1. Karya yang dikumpulkan pada batas waktu Tahap Preliminary (**6 Januari 2027 pukul 23.59 WIB**) bersifat final dan dikunci. Finalis **dilarang mengubah kode sumber, arsitektur sistem, maupun fitur inti aplikasi** setelah batas waktu tersebut.
2. **Aktivitas yang TIDAK dihitung sebagai perubahan karya (diperbolehkan):**
   - *restart* server,
   - *redeploy* pada *commit* yang sama,
   - perpanjangan hosting,
   - pengisian ulang kuota atau API key,
   - reset serta penambahan akun demo berdata dummy, dan
   - perekaman video cadangan atas versi yang sudah dibekukan.
3. Tautan atau berkas rilis aplikasi berjalan (*live deployment*) wajib tetap aktif tanpa hambatan otorisasi hingga akhir masa Voting Juara Favorit (**19 Januari 2027 pukul 23.59 WIB**), disertai akun demo bila diperlukan.
4. Tautan *preview* karya pada QR Code poster wajib dapat diakses tanpa login dan aktif minimal hingga **19 Januari 2027 pukul 23.59 WIB**.
5. Setelah 19 Januari 2027, tim diimbau tetap menjaga ketersediaan aplikasi demi kelancaran eksibisi atau demonstrasi seremonial pada Awarding (**30 Januari 2027**).

## 2. Ketentuan Pitch Deck (hal. 21)

- **Tenggat unggah:** Sebelum **16 Januari 2027 pukul 23.59 WIB** melalui Dashboard Peserta.
- **Isi wajib dalam Pitch Deck:**
  - Dirancang untuk alokasi presentasi dan *live demo* maksimal 10 menit,
  - **Wajib** menyertakan daftar *library* dan *dependency* utama beserta lisensinya,
  - **Wajib** menyertakan deklarasi penggunaan alat AI,
  - **Wajib** memastikan seluruh data yang ditampilkan berupa data sintetis/dummy atau data publik terbuka sesuai lisensi.

### Format Pitch Deck

| Butir | Ketentuan |
| --- | --- |
| **Struktur penulisan** | Bebas, dirancang untuk alokasi presentasi dan live demo 10 menit, wajib memuat daftar library/dependency beserta lisensi |
| **Format dan ukuran berkas** | PDF (`.pdf`), maksimal **20 MB** |
| **Jumlah slide** | Maksimal **15 slide**, tidak termasuk cover dan lampiran |
| **Penamaan berkas** | `SoftDev_Nama Tim_Nama Ketua Tim_PitchDeck` → Tim: `SoftDev_0xAlPha_Andika Putra_PitchDeck.pdf` |

## 3. Ketentuan Live Demo dan Sesi Tanya Jawab (hal. 22)

1. Produk wajib berjalan sebagai aplikasi fungsional nyata (*working software*), bukan gambar rancangan maupun sekadar pemutaran ulang video.
2. **Jadwal & durasi:** Daring melalui Zoom pada **17 Januari 2027**, terdiri dari **10 menit** presentasi + *live demo* (melalui *screen share*), dilanjutkan **10 menit** sesi tanya jawab bersama dewan juri. *(Peringatan timekeeper menit ke-8 & ke-9; berhenti otomatis di menit ke-10; terlambat >15 menit = mengundurkan diri — hal. 9.)*
3. **Kemandirian tim:** Seluruh proses presentasi, pengendalian slide/*screen share*, *live demo*, dan sesi tanya jawab wajib dijalankan penuh oleh anggota tim yang terdaftar. Mentor, guru, atau dosen pembimbing dilarang masuk ruang penjurian maupun mendampingi selama sesi Final.
4. **Video demonstrasi cadangan wajib:** Finalis wajib menyiapkan video demonstrasi cadangan sebelum hari-H Final (berupa video demonstrasi Preliminary atau rekaman baru atas versi karya yang sudah dibekukan).
5. **Prosedur kendala teknis saat live demo:**
   - Tim diberi waktu pemulihan maksimal **2 menit** (termasuk beralih ke perangkat cadangan), dengan **timer presentasi 10 menit tetap berjalan**.
   - Jika setelah 2 menit sistem belum dapat didemonstrasikan, tim segera beralih ke video demonstrasi cadangan.
   - Bila video cadangan tidak tersedia, penilaian mengikuti rubrik atas aspek yang telah tersampaikan.
6. **Penguasaan teknis anggota:** Seluruh anggota tim yang mempresentasikan wajib mampu menjelaskan kode sumber, alur fitur, arsitektur sistem, serta logika kerja agen AI secara mendalam pada sesi tanya jawab bersama dewan juri.

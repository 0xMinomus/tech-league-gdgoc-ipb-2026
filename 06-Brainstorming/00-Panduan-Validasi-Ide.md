---
title: Panduan Validasi Ide Berbasis Syarat Guidebook
category: brainstorming
source: Guidebook Software Development · Tech League GDGoC IPB 2026/27
pages: 7, 12-13, 15-18, 20, 23-24
tags:
  - brainstorming
  - validasi
  - checklist
updated: 2026-12-21
---

# Panduan Validasi Ide Berbasis Syarat Guidebook

Dokumen ini berisi **gerbang verifikasi objektif (Ya/Tidak)** yang diturunkan langsung dari ketentuan wajib dan indikator rubrik pada [[software-development (1).pdf]]. Tidak ada saran domain, preferensi teknologi, atau contoh di luar guidebook.

---

## Gerbang 1 — Kesesuaian Tema & 4 Kriteria Agen AI (Wajib, hal. 7 & hal. 15)

- [ ] **Masalah Ekonomi Digital (hal. 4, 7, 16, 23):** Apakah masalah berada di sektor ekonomi digital dan memiliki **satu target pelanggan utama** yang jelas serta bukti pendukung (data atau fakta lapangan)?
- [ ] **Beyond Text Generation (hal. 7):** Apakah sistem bukan sekadar chatbot tanya-jawab (*prompt-response wrapper*) yang hanya mengembalikan teks?
- [ ] **Tool Calling / Action Execution (hal. 7):** Apakah agen AI berinteraksi secara terprogram dengan lingkungannya (API internal/eksternal, kueri basis data, baca/tulis berkas, atau webhook pihak ketiga)?
- [ ] **Reasoning & Task Decomposition (hal. 7):** Apakah agen menerima instruksi tingkat tinggi, memecahnya menjadi *sub-tasks*, dan mengeksekusinya secara berurutan atau adaptif?
- [ ] **Human-in-the-Loop (hal. 7):** Apakah ada gerbang persetujuan (*approval gate/checkpoint*) yang eksplisit sebelum agen mengeksekusi keputusan/aksi kritis secara permanen?

## Gerbang 2 — Bentuk Produk & Kelayakan Teknis (Wajib, hal. 15–18, 21–22)

- [ ] **Platform diterima (hal. 15):** Berbentuk aplikasi web (*browser-based*), aplikasi ponsel (Android/iOS), atau aplikasi desktop (Windows/macOS/Linux)?
- [ ] **Aplikasi interaktif utuh (hal. 15):** Memiliki antarmuka pengguna **dan** logika backend (bukan CLI prompt / model mentah / gambar rancangan)?
- [ ] **Batas no-code (hal. 15):** Tidak dibangun menyeluruh dengan platform no-code?
- [ ] **3–5 Fitur Utama (hal. 16):** Ruang lingkup produk terdefinisi jelas dalam 3–5 fitur utama?
- [ ] **Dapat didemonstrasikan 1 take 90 detik–3 menit (hal. 18):** Apakah alur pengguna inti → eksekusi agen AI terlihat → *human-in-the-loop* dapat direkam utuh dalam satu take berkelanjutan berdurasi 90 detik–3 menit?
- [ ] **Dapat di-deploy & diuji mandiri juri (hal. 17, 21):** Apakah aplikasi dapat diakses juri (*smoke test*) dan aktif minimal hingga 19 Januari 2027 pukul 23.59 WIB?
- [ ] **Siap Live Demo 10 menit + Q&A 10 menit (hal. 22, 24):** Apakah seluruh anggota tim memahami kode sumber, arsitektur, algoritma, dan logika agen AI (*code ownership*)?

## Gerbang 3 — Kepatuhan, Data, dan Orisinalitas (Wajib, hal. 12–13, 20, 25)

- [ ] **Data sintetis / open data (hal. 13, 18, 20, 21):** Apakah seluruh pengujian, video demonstrasi, dan presentasi hanya memakai data sintetis/dummy atau data publik terbuka sesuai lisensi (atau data nyata dengan persetujuan tertulis pemilik data)?
- [ ] **Orisinalitas (hal. 12, 20):** Belum pernah memenangkan kompetisi tingkat mana pun; dikerjakan penuh oleh anggota tim tanpa pihak eksternal pada logika inti/antarmuka utama/arsitektur?
- [ ] **Jika mengadaptasi proyek lama (hal. 20, 28):** Apakah fitur agen AI (*tool calling*, otonomi, *human-in-the-loop*) dibangun secara signifikan selama 7 Desember 2026–6 Januari 2027 dan siap dideklarasikan di Proposal Teknis serta Surat Pernyataan Orisinalitas?
- [ ] **Kelayakan waktu pengerjaan (hal. 5, 8):** Dapat diselesaikan utuh (produk + deploy + proposal + poster + video + surat orisinalitas) sebelum **6 Januari 2027 pukul 23.59 WIB**?

## Referensi Bobot untuk Perbandingan Antar Kandidat Ide

Saat membandingkan beberapa kandidat ide yang lolos semua gerbang di atas, gunakan bobot resmi pada:
- [[01-Rubrik-Preliminary]] (25% Agen AI & HITL · 20% Fungsionalitas · 20% Masalah & Nilai Solusi · 15% Arsitektur · 10% UI/UX & Poster · 10% Dampak & Keberlanjutan)
- [[02-Rubrik-Final]] (30% Live Demo & Agen AI · 25% Penguasaan Teknis & Q&A · 20% Fungsionalitas & Stabilitas · 15% Presentasi & Pitch Deck · 10% UI/UX & Kesiapan Pengguna)

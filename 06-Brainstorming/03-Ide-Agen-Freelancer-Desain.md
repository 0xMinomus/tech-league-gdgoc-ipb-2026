---
title: Ide — Agen Kesepakatan untuk Desainer Freelance
category: brainstorming
source: Brainstorming Anggra; syarat dari Guidebook hal. 5, 7, 12-13, 15-18, 20, 23-24
tags:
  - brainstorming
  - kandidat-ide
status: draf-untuk-diskusi-tim
updated: 2026-12-26
---

# Agen Kesepakatan untuk Desainer Freelance *(nama kerja)*

> Agen yang mengubah chat klien berbahasa santai menjadi kesepakatan yang punya bukti.

**Cara membaca:** **[DIPILIH]** = sudah dipilih Anggra, belum dibahas tim. **[USULAN]** = saran yang masih terbuka. **[CARI]** = data belum ada.
Bagian tanpa tanda adalah penjabaran dari dua yang pertama.

## 1. Masalah & Target Pelanggan (Proposal Bagian B · Bobot Preliminary 20%)

- **Sektor ekonomi digital yang disasar:** jasa kreatif digital yang dijual lewat chat.
- **Target satu pelanggan utama (*primary customer*):** desainer grafis freelance yang bekerja sendiri dan mengurus klien lewat WhatsApp. **[DIPILIH]**
- **Rumusan masalah nyata:** kesepakatan kerja tercecer di chat. Empat akibatnya, dari pengalaman Anggra sebagai freelancer:
  1. *Brief* tidak jelas dan harus ditanyakan ulang.
  2. Jadwal antarproyek bentrok.
  3. Revisi melebar tanpa biaya tambahan. **Ini masalah andalan produk. [USULAN]**
  4. Pembayaran telat dan sungkan menagih.
- **Bukti pendukung:**
  - BPS: ekonomi kreatif menyerap 27,4 juta tenaga kerja pada 2025 ([BPS](https://www.bps.go.id/id/news/2025/11/17/805/bps-ekonomi-kreatif-serap-tenaga-kerja-27-4-juta-tahun-2025.html)). Ini **bukan** jumlah freelancer.
  - Survei PayPal 2017: lebih dari separuh pekerja lepas di Asia Tenggara pernah tidak dibayar ([Merdeka](https://www.merdeka.com/uang/survei-mayoritas-pekerja-lepas-di-asia-tenggara-pernah-tak-dibayar.html)). Data lama dan bukan angka khusus Indonesia.
  - **[CARI]** Wawancara 5–8 desainer freelance: seberapa sering revisi melebar, berapa kerugiannya, dan cara mereka menanganinya sekarang.
- **Batasan ruang lingkup masalah:** satu desainer, klien langsung, proyek desain grafis dengan jatah revisi. Tidak mencakup agensi, *marketplace* jasa, pajak, dan sengketa hukum.
- **Solusi eksisting & pembeda:**
  - [Scope Creep Detector (Notion)](https://www.notion.com/custom-agent-templates/scope-creep-detector) sudah menilai permintaan klien dan membuat draf biaya tambahan. [Bonsai](https://resources.rework.com/id/tools/ai-tools/best-ai-tools-for-freelancers-2026) mengurus proposal, kontrak, dan *invoice*. **Jadi deteksi revisi saja bukan hal baru.**
  - Pembeda yang diusulkan: membaca ekspor chat WhatsApp berbahasa Indonesia santai, setiap keputusan menunjuk kutipan chat dan butir kesepakatannya, dan klien menyetujui lewat tautan tanpa akun.
  - **[CARI]** Pesaing lokal. Pencarian awal belum menemukannya, tetapi masih singkat.

## 2. Bentuk Produk & 3–5 Fitur Utama (Proposal Bagian C · hal. 15–16)

- **Platform produk:** Web. **[USULAN]** Juri cukup membuka tautan.
- **Fitur Utama 1 — Pembaca chat:** unggah ekspor chat WhatsApp (`.txt`) **[DIPILIH]**, lalu agen menyusun *brief* dan daftar info yang kurang.
- **Fitur Utama 2 — Penawaran:** agen membaca *rate card*, mengecek jadwal proyek lain, lalu mengusulkan harga dan tenggat.
- **Fitur Utama 3 — Penjaga kesepakatan (andalan):** agen mencocokkan permintaan baru dengan kesepakatan, menghitung sisa jatah revisi, dan mengusulkan biaya tambahan.
- **Fitur Utama 4 — Tagihan:** *invoice* dari kesepakatan dan jadwal pengingat pembayaran.
- **Fitur Utama 5 — Persetujuan dan riwayat:** halaman persetujuan klien lewat tautan tanpa akun **[DIPILIH]**, plus riwayat seluruh aksi agen.

**Tidak dibangun untuk lomba:** API WhatsApp, pembayaran asli, aplikasi ponsel, transkripsi *voice note*.
Pesan ke klien dibuka lewat tautan `wa.me` dengan teks terisi; desainer sendiri yang menekan kirim.

## 3. Pemetaan 4 Kriteria Teknis Wajib Agentic AI (hal. 7 · Bobot Preliminary 25% / Final 30%)

| Kriteria Wajib | Rancangan Konkret pada Ide Ini |
| --- | --- |
| **1. Beyond Text Generation** | Hasil kerja agen tersimpan sebagai data proyek, kesepakatan, permintaan revisi, dan *invoice* yang mengubah status proyek. |
| **2. Tool Calling / Action Execution** | `baca_chat`, `ambil_rate_card`, `cek_jadwal`, `buat_penawaran`, `ambil_kesepakatan`, `catat_permintaan`, `buat_biaya_tambahan`, `buat_invoice`, `jadwalkan_pengingat`. |
| **3. Reasoning & Task Decomposition** | Instruksi "urus chat baru dari Klien X" dipecah menjadi baca → pisahkan permintaan → cocokkan → hitung → buat draf. Jalurnya berbeda untuk klien baru, revisi dalam jatah, dan permintaan di luar kesepakatan. |
| **4. Human-in-the-Loop** | Penawaran, biaya tambahan, *invoice*, dan pengingat berstatus draf sampai desainer menyetujui, mengubah, atau menolak. *Backend* yang menahan aksinya, bukan sekadar tombol di layar. |

## 4. Garis Besar Arsitektur & Data (Proposal Bagian D · Bobot Preliminary 15%)

Seluruh bagian ini **[USULAN]**, menunggu keputusan Art dan Andika.

- **Komponen Frontend:** Flutter Web, karena sudah dipakai di Coora. Kode lama yang dipakai ulang wajib dideklarasikan.
- **Komponen Backend & Database:** *(diisi Art)*
- **Data inti:** klien, proyek, kesepakatan (beserta versinya), permintaan, persetujuan, *invoice*, riwayat aksi agen.
- **Model / Framework AI & Alat Eksternal/API:** *(diisi Art)*, dengan syarat mendukung *tool calling*.
- **Pembagian kerja AI dan kode:** AI memahami chat dan memilih alat. Harga, sisa revisi, dan bentrok jadwal dihitung kode biasa supaya hasilnya tetap.
- **Sumber data demo:** chat, klien, dan proyek fiktif buatan tim.
- **Rencana deployment & akses juri:** satu URL publik dengan akun demo berisi data siap uji, aktif minimal hingga 19 Januari 2027.

## 5. Skenario Alur End-to-End Video Demonstrasi 90 Detik–3 Menit (hal. 18)

1. **Alur pengguna inti (awal → selesai):** unggah chat klien baru → *brief* dan penawaran → klien menyetujui lewat tautan → unggah chat lanjutan → biaya tambahan → *invoice*.
2. **Bukti visual eksekusi agen AI:** riwayat aksi menampilkan alat yang dipanggil dan hasilnya. Pada chat lanjutan, agen menandai "revisi ke-4, jatah 3" beserta kutipan chatnya.
3. **Momen gerbang persetujuan manusia:** desainer mengubah nominal biaya tambahan lalu menyetujuinya. Tautan klien baru aktif setelah itu.

## 6. Dampak Terukur & Peta Jalan Pasca-Kompetisi (Proposal Bagian F · Bobot Preliminary 10%)

- **Tolak ukur yang diusulkan** (belum ada angkanya):
  - waktu dari chat masuk sampai penawaran siap, dibandingkan cara manual;
  - ketepatan agen menandai permintaan di luar kesepakatan pada kumpulan chat uji;
  - nilai pekerjaan tambahan yang berhasil ditagih.
- **Potensi implementasi nyata:** ekspor chat adalah fitur bawaan WhatsApp, jadi desainer tidak perlu memindahkan klien ke aplikasi lain.
- **Roadmap pasca-kompetisi:** uji dengan desainer nyata → integrasi API WhatsApp resmi → bidang freelance kreatif lain.

## 7. Pemeriksaan Kepatuhan & Kelayakan Waktu (s.d. 6 Januari 2027, 23.59 WIB)

- **Status proyek:** baru 100% *(berubah bila ada kode Coora yang dipakai)*.
- **Risiko teknis utama & mitigasi:**

| Risiko | Mitigasi |
| --- | --- |
| Agen salah menilai permintaan | Tampilkan kutipan, sediakan status "perlu dicek", desainer selalu bisa mengoreksi |
| Isi chat memuat perintah untuk mengelabui agen | Isi chat diperlakukan sebagai data; aksi kritis tetap tertahan persetujuan |
| Format ekspor chat berbeda antara Android dan iOS | Uji keduanya; pilih satu dahulu bila waktu habis |
| Layanan AI lambat atau kuota habis saat penilaian | Pesan gagal yang jelas, tombol coba lagi, pantau kuota sampai 19 Januari |
| Waktu tersisa 11 hari per 26 Desember | Dahulukan Fitur 1, 3, dan 5; Fitur 2 dan 4 cukup versi sederhana |

- **Hasil cek [[00-Panduan-Validasi-Ide]]:** **Belum lolos.** Yang kurang: bukti lapangan (Gerbang 1), pilihan *backend* dan model AI, serta kepastian waktu pengerjaan dari seluruh tim (Gerbang 3).

## Keputusan yang Dibutuhkan dari Tim

1. Apakah ide ini dipilih, atau ada kandidat lain yang dibandingkan?
2. Apakah penjaga revisi disepakati sebagai fitur andalan?
3. *Backend*, basis data, dan model AI apa yang dipakai? *(Art)*
4. Siapa yang mewawancarai desainer, dan kapan selesai?
5. Apa nama produknya?

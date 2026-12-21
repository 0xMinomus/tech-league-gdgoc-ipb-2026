---
title: Tema dan 4 Kriteria Teknis Wajib Agentic AI
category: kompetisi
source: Guidebook Software Development · Tech League GDGoC IPB 2026/27
pages: 7, 15, 23, 24, 28
tags:
  - kompetisi
  - tema
  - agentic-ai
  - kriteria-wajib
  - brainstorming-anchor
updated: 2026-12-21
---

# Tema dan 4 Kriteria Teknis Wajib Agentic AI

> **Sumber:** [[software-development (1).pdf]] — hal. 7 (utama), hal. 15, hal. 23, hal. 24, dan hal. 28.

## Tema Resmi

**`"Agentic Era: Human-AI Collaboration in the Digital Economy"`**

## 4 Kriteria Teknis Wajib Integrasi Agen AI (hal. 7)

Solusi yang dirancang pada cabang Software Development **wajib** mengintegrasikan agen AI dengan keempat kriteria teknis berikut:

### 1. Bukan Sekadar Model/Chatbot Respons Teks (*Beyond Text Generation*)

Sistem bukan sekadar antarmuka tanya-jawab (*prompt-response wrapper*) yang hanya mengembalikan teks tanpa memicu proses komputasi atau aksi sistem lanjutan.

### 2. Kemampuan Eksekusi Aksi (*Tool Calling / Action Execution*)

Agen AI wajib dirancang mampu berinteraksi dengan lingkungannya secara terprogram untuk menyelesaikan tujuan pengguna. Contoh mekanisme yang disebut dalam guidebook:
- memanggil API internal/eksternal,
- melakukan kueri ke basis data,
- membaca/menulis berkas, atau
- memicu webhook layanan pihak ketiga.

### 3. Perencanaan dan Siklus Otonomi (*Reasoning & Task Decomposition*)

Agen memiliki logika untuk:
- menerima instruksi tingkat tinggi dari pengguna,
- memecahnya menjadi tahapan kerja (*sub-tasks*), dan
- mengeksekusinya secara berurutan atau adaptif.

### 4. Kendali Manusia (*Human-in-the-Loop*)

Sistem wajib memiliki gerbang persetujuan (*approval gate/checkpoint*). Manusia bertindak sebagai penentu tujuan akhir dan validator keputusan kritis sebelum aksi tersebut dieksekusi secara permanen oleh agen. Contoh keputusan kritis yang disebut dalam guidebook:
- otorisasi transaksi,
- modifikasi data sensitif, atau
- pemicu aksi eksternal berisiko.

## Ketentuan Terkait Implementasi Model AI (hal. 28)

- Peserta **tidak wajib** melatih model AI dari nol.
- Peserta **boleh** memakai API model/framework AI yang sudah ada (contoh yang disebut di guidebook: OpenAI, Gemini, LangChain, dll.), selama aplikasi memiliki alur kerja agen otonom (*tool calling*/eksekusi aksi) dan kendali manusia (*human-in-the-loop*), bukan sekadar chatbot tanya-jawab biasa.

## Hubungan dengan Rubrik Penilaian

| Tahap | Kriteria Terkait | Bobot | Rujukan |
| --- | --- | --- | --- |
| Preliminary | Implementasi Agen AI & Kolaborasi Manusia | **25%** | [[01-Rubrik-Preliminary]] |
| Final | Demonstrasi Live & Eksekusi Agen AI | **30%** | [[02-Rubrik-Final]] |

## Penggunaan untuk Brainstorming

Gunakan 4 kriteria di atas sebagai gerbang validasi pada [[00-Panduan-Validasi-Ide]] dan [[01-Template-Eksplorasi-Ide]].

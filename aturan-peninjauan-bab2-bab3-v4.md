# Aturan Utama Peninjauan Kesesuaian Bab 2, Bab 3, dan Daftar Pustaka (v4)

Dokumen ini adalah **aturan wajib** yang harus dibaca dan dipatuhi pada setiap sesi/balasan selama proses peninjauan dan penulisan ulang antara **Daftar Pustaka**, **Bab 2**, dan **Bab 3**.

---

## 0. Pembaruan Ruang Lingkup Penelitian (Konteks Aktif)

- **Tanpa IndoBERT, Tanpa Multi-Task Learning (MTL), Tanpa Modul NLP Terpisah:**
  - Penelitian ini **tidak jadi menerapkan IndoBERT maupun MTL**.
  - Seluruh pemrosesan teks, ekstraksi entitas gejala/klinis, dan normalisasi input pengguna **sepenuhnya berbasis Large Language Model (LLM)** (serta VLM untuk pemrosesan visual).
  - Seluruh penyebutan *IndoBERT*, *MTL*, atau *pipeline NLP terpisah* pada **Bab 2** (termasuk `2.10`) dan **Bab 3** (termasuk `3.1`, `3.3.1`, `3.3.2`, `3.3.3`, `3.4.3`, dan diagram alir) harus dihapus atau diganti dengan pendekatan berbasis LLM (*MultiGraph-Vet*, Zhang et al., 2026).
- **Kesepakatan Penyederhanaan Sumber & Eksperimen:**
  - `Peng et al. (2024/2025)` **dihapus**; `Dual-Path Retrieval` dan mekanisme keselamatan merujuk pada **Zhang et al. (2026)** (*MultiGraph-Vet*), sedangkan `BGE-M3` tetap merujuk **Chen et al. (2024)**.
  - Evaluasi VLM hanya membandingkan **E0 (*baseline pretrained*)** vs **E1 (*LoRA adapter*)** tanpa pembahasan kuantisasi.
  - Evaluasi *retrieval* & keamanan sistem mengadopsi **2 metrik ringkas** dari **Zhang et al. (2026)**: **Candidate Recall@K (`CR@K`)** dan **Safe Interception Rate (`SIR`)**.

---

## 1. Hierarki Sumber Kebenaran (*Source of Truth*)

1. **Sumber Kebenaran Paling Utama — Daftar Penelitian Acuan (Daftar Pustaka):**
   - Seluruh isi dari sumber-sumber referensi yang telah terverifikasi (termasuk `sumber.txt`, sumber URL/PDF yang diimpor ke notebook, serta catatan status akses pada `pelacakan-sumber-terbatas.md`) merupakan landasan kebenaran tertinggi.
2. **Sumber Kebenaran Khusus Evaluasi — Bab 2 Bagian 2.9:**
   - Khusus untuk **bagian evaluasi**, **Bab 2 Bagian 2.9** menjadi sumber kebenaran alur. Bagian evaluasi pada Bab 3 (`3.6`) harus selaras dengan alur di Bagian 2.9 dan tetap valid terhadap Daftar Pustaka.
3. **Sumber Kebenaran Selain Evaluasi — Bab 3 (Metodologi):**
   - Untuk seluruh bagian **di luar evaluasi**, **Bab 3** menjadi acuan kebenaran bagi Bab 2, **dengan syarat** Bab 3 tersebut valid terhadap Daftar Penelitian Acuan.

---

## 2. Aturan Ketat Sitasi & Verifikasi Verbatim (Wajib)

1. **Kutipan Langsung (Verbatim) Terlebih Dahulu:**
   - Sebelum mengutip suatu sumber untuk mendukung klaim, definisi, rumus, atau argumen apa pun, wajib mengambil dan mencatat **kutipan langsung (verbatim)** dari sumber primer di notebook terlebih dahulu guna memastikan validitasnya.
2. **Sitasi per Kalimat Sebelum Tanda Titik:**
   - Setiap kalimat yang mengandung fakta, angka, definisi, atau argumen dari sumber referensi wajib diakhiri dengan sitasi `(Penulis, Tahun)` tepat sebelum tanda titik.
3. **Dilarang Menumpuk Sitasi di Akhir Paragraf:**
   - Dilarang keras menggabungkan atau menumpuk beberapa sitasi sekaligus di akhir paragraf (misalnya menaruh `(Penulis A, 2020; Penulis B, 2022)` sebagai penutup satu paragraf utuh). Setiap kalimat yang bersumber dari referensi harus berdiri dengan sitasinya masing-masing.
4. **Pemisahan Jelas antara Data/Sumber dan Pemikiran Sendiri:**
   - Jika ada kalimat analisis, transisi, atau rancangan yang berasal dari pemikiran penulis sendiri (bukan dari sumber), **jangan beri sitasi** agar batas antara data sumber dan opini/rancangan peneliti terlihat jelas.

---

## 3. Alur Validasi Berjenjang

### A. Untuk Bagian Selain Evaluasi
1. **Langkah 1 — Cek Bab 3 $\rightarrow$ Daftar Pustaka:**
   - Periksa terlebih dahulu setiap klaim, metode, arsitektur, dan alur pada **Bab 3** terhadap **Daftar Penelitian Acuan** (dengan verifikasi verbatim).
   - Jika terdapat klaim atau metode di Bab 3 yang tidak sesuai atau tidak berdasar pada referensi, bagian tersebut langsung ditandai **SALAH / TIDAK VALID** dan dicatat ke dalam daftar pelacakan klaim salah (*error log*).
2. **Langkah 2 — Cek Bab 2 $\rightarrow$ Bab 3:**
   - Setelah Bab 3 divalidasi terhadap referensi, periksa kesesuaian **Bab 2** terhadap **Bab 3**.
   - Jika Bab 2 mengikuti bagian Bab 3 yang sudah ditandai salah terhadap referensi, ketidaksesuaian/kesalahan berantai tersebut juga harus ditandai agar ikut diperbaiki.

### B. Untuk Bagian Evaluasi
1. Jadikan **Bab 2 Bagian 2.9** sebagai alur sumber kebenaran utama untuk bagian evaluasi.
2. Cocokkan bagian evaluasi di **Bab 3** terhadap **Bab 2 Bagian 2.9**, serta pastikan keduanya tetap valid terhadap **Daftar Penelitian Acuan**.

---

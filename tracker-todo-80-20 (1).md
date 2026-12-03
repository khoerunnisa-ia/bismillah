# Tracker To-Do Penyelesaian Penelitian & Perbaikan Error (Pendekatan 80/20)

Dokumen ini memecah seluruh pekerjaan penyelarasan **Daftar Pustaka $\leftrightarrow$ Bab 3 $\leftrightarrow$ Bab 2** hingga ke akarnya menggunakan prinsip **Pareto 80/20**, sesuai aturan pada `aturan-peninjauan-bab2-bab3-v2.md` dan temuan pada `error-log-bab2-bab3.md`.

---

## Analisis Akar Masalah (Prinsip 80/20)

Dari **16 temuan error (`E1`–`E16`)** dan seluruh kesenjangan antar-bab, **80% ketidaksesuaian bersumber dari 3 akar masalah utama (20% kerja inti)**:

1. **Akar #1 — Pergeseran Arsitektur Teks (IndoBERT/MTL $\rightarrow$ 100% LLM + MultiGraph-Vet):**
   - Pembatalan IndoBERT & MTL memengaruhi banyak titik sekaligus (`E3`, `E8`, serta hilangnya sub-bab `3.4.5–3.4.10` pada `E7`). Menyelesaikan arsitektur LLM + *Dual-Path Retrieval* di Bab 3 otomatis meluruskan narasi di Bab 2 (`2.1.5`, `2.4`, `2.7`, `2.10`).
2. **Akar #2 — Belum Terkuncinya Kontrak Evaluasi di Bab 2 Bagian `2.9`:**
   - Karena `2.9` adalah *Source of Truth* evaluasi, kekosongan evaluasi *Retrieval/LLM* dan *SHACL/SVR* di `2.9` memicu ketidaksesuaian berantai pada `3.4.1` dan `3.6.1–3.6.7` (`E12`–`E16`).
3. **Akar #3 — Sitasi Akar yang Salah & Sitasi Luar Belum Tersinkronisasi:**
   - Salah kutip `Zhang et al. (2026)` ("FARM") dan `Abu-Salih et al. (2023)` (*Healthcare KG*) di Bab 3 merembet ke Bab 2 (`E1`, `E2`, `E9`), ditambah sisa sitasi luar di Bab 2 (`E10`) serta penyesuaian isi `ChickVLM` & `GraphRAG-Vet` (`E11`).

---

## Fase 1 (20% Prioritas Kritis — Mengunci Sumber Kebenaran Evaluasi: Bab 2 Bagian `2.9`)

> **Mengapa pertama?** Sesuai aturan, **Bab 2 Bagian `2.9`** adalah sumber kebenaran mutlak untuk alur evaluasi. Mengunci `2.9` terlebih dahulu mencegah pekerjaan ulang saat mengisi `3.6`.

- [ ] **T1.1 — Putuskan & Tambah Evaluasi Retrieval + Normalisasi Gejala LLM di `2.9` (`E16`)**
  - *Akar:* `3.3.3` menjanjikan evaluasi retrieval GraphRAG, tetapi `2.9` belum memuat metriknya (dan evaluasi IndoBERT NER harus dihapus).
  - *Aksi:* Tambahkan sub-bab baru di `2.9` (mis. `2.9.3` sebelum Evaluasi Dokter Hewan) untuk mengevaluasi **Retrieval & Keamanan Klinis** mengadopsi **Zhang et al. (2026)** (*Candidate Recall@K, Diagnostic Accuracy, Safe Interception Rate [SIR], Hallucination Rate [HR]*) dan/atau **Osipjan et al. (2025)** (*MRR, MAP, Hit@10*).
  - *DoD:* Metrik retrieval + normalisasi gejala berbasis LLM tertulis eksplisit beserta rumus dan acuannya.
- [ ] **T1.2 — Tambahkan Validasi Struktural (`SHACL / SVR`) di `2.9.1` (`E15`)**
  - *Akar:* Bab 3 (`3.4.1` Langkah 5.1) mengukur *Structural Validity Rate (SVR)* memakai SHACL, sedangkan `2.9.1` belum menyebutkannya.
  - *Aksi:* Tambahkan 1 paragraf/poin tentang validasi struktural berbasis SHACL dan metrik `SVR` di `2.9.1`.
  - *DoD:* Semua metrik evaluasi KG (`SVR`, `FSR`, `CQCR`, `ER`) terdefinisi di `2.9.1` dengan sitasi valid (**Sokolova & Lapalme, 2009** tetap dipertahankan).
- [ ] **T1.3 — Kunci Skenario Eksperimen VLM di `2.9.2` (`E6`)**
  - *Akar:* Konflik antara `E0 vs E1` (tanpa kuantisasi di `3.4.4`) dan catatan akhir Bab 3 (`Base, Quantize, Quantize + Fine-Tune`).
  - *Aksi:* Putuskan skenario final (apakah tetap `E0 vs E1` atau menyertakan model terkuantisasi) lalu nyatakan secara tegas di `2.9.2`.
  - *DoD:* Skenario model VLM di `2.9.2` bersifat final dan tunggal.

---

## Fase 2 (Inti Metodologi — Memperbaiki & Melengkapi Bab 3 sebagai Sumber Kebenaran Selain Evaluasi)

> **Mengapa kedua?** Sesuai aturan berjenjang, **Bab 3 $\rightarrow$ Referensi** harus valid lebih dulu sebelum Bab 2 disesuaikan ke Bab 3.

### 2A. Pembersihan Error Sitasi & Konsistensi Internal Bab 3
- [ ] **T2.1 — Perbaiki Sitasi Salah `Zhang et al. (2026)` "FARM" di `3.4.1` (`E1`)**
  - *Aksi:* Hapus penyebutan "penelitian FARM" pada `3.4.1` Tahap 3; sesuaikan rujukan `Zhang et al. (2026)` ke konteks **MultiGraph-Vet** (atau ganti dengan `Zhang & Soh, 2024` / `Hofer et al., 2024` untuk representasi triple & *relation existence*).
- [ ] **T2.2 — Perbaiki Sitasi Salah `Abu-Salih et al. (2023)` di `3.4.1` (`E2`)**
  - *Aksi:* Hapus klaim *taksonomi Healthcare Knowledge Graph*; alihkan rujukan konstruksi & taksonomi KG ke **Hogan et al. (2021/2022)**, **Hofer et al. (2024)**, atau **Xu et al. (2023)** (pemisahan Domain KG & Case KG).
- [ ] **T2.3 — Perbaiki Typo `FOA`, Inkonsistensi Data Ceva (`3.3.2`), & Tahun `Hu et al.` (`E4`, `E5`)**
  - *Aksi:* Ubah `FOA` $\rightarrow$ `FAO` di `3.3.2`; selaraskan status data Ceva 2024–2026 antara `3.3.2` dan `2.1.2` *(beserta catatan keterbatasan akses URL Ceva)*; ubah `Hu et al. (2021)` $\rightarrow$ **Hu et al. (2022)** di `3.4.4`.
- [ ] **T2.4 — Rapikan Draf `3.4.2` & Sinkronkan Skenario Kuantisasi `3.4.4` (`E6`, `E7`)**
  - *Aksi:* Hapus/gabungkan paragraf draf mentah `3.4.2` (tautan `arXiv:2309.17255v1`) ke struktur perancangan KG yang rapi di `3.4.1`/`3.4.2`; sinkronkan `3.4.4` dengan keputusan `T1.3`.

### 2B. Penggantian Modul Teks (IndoBERT/MTL $\rightarrow$ 100% LLM) & Pengisian Sub-bab Kosong
- [ ] **T2.5 — Hapus Total IndoBERT/MTL pada `3.1`, `3.3.1–3.3.3`, dan Diagram Alir (`E3`)**
  - *Aksi:* Ganti seluruh penyebutan *IndoBERT NER* / *NLP terpisah* menjadi **Modul Ekstraksi & Normalisasi Gejala Berbasis LLM** (serta pastikan tidak ada kontradiksi pengecualian konteks lingkungan/vaksin dengan `Case KG`).
- [ ] **T2.6 — Tulis Ulang `3.4.3` Menjadi Perancangan Modul Ekstraksi & Normalisasi Gejala Berbasis LLM (`E3`)**
  - *Aksi:* Ganti seluruh rancangan token classification 13 label BIO dengan pendekatan *prompt-based symptom normalization & query rewriting* berbasis LLM mengadopsi **Zhang et al. (2026)** (*MultiGraph-Vet*), lengkap dengan format output terstruktur (JSON) untuk gejala klinis & konteks lingkungan/vaksin.
- [ ] **T2.7 — Tulis Lengkap Sub-bab `3.4.5` s/d `3.4.10` (`E7`)**
  - `3.4.5` *Entity Linking & Normalization*: Pemetaan gejala ternormalisasi & temuan visual VLM ke node pada Domain KG dan Case KG (**Zhang et al., 2026**; **Hofer et al., 2024**).
  - `3.4.6` *Logic Collision Handling*: Mekanisme *multimodal logic-collision / consistency check* antara bukti visual VLM, gejala teks pengguna, dan aturan pada KG sebelum retrieval (**Zhang et al., 2026**).
  - `3.4.7` *Structured Query Representation*: Pembentukan kueri terstruktur (Cypher / subgraf kandidat) yang menggantikan atau melengkapi pencarian bebas.
  - `3.4.8` *Dual-Path Hybrid Retrieval*: Implementasi **Path A** (*Dense Vector Matching* menggunakan `BGE-M3` dari **Chen et al., 2024**) dan **Path B** (*Rule-Guided Hybrid Matching* dengan rumus `Score(d)` dari **Zhang et al., 2026**).
  - `3.4.9` *Context Fusion & Constrained Answer Generation*: Penggabungan hasil *dual-path* dan pembatasan penalaran LLM hanya pada bukti terambil (*constrained reasoning*, **Zhang et al., 2026**; **Lewis et al., 2020**).
  - `3.4.10` *Implementasi & Integrasi Sistem*: Alur integrasi antar-modul (Input $\rightarrow$ VLM + LLM Normalizer $\rightarrow$ Logic Collision $\rightarrow$ Dual-Path Retrieval $\rightarrow$ Constrained LLM Response).

### 2C. Penyelarasan Penuh Evaluasi Bab 3 (`3.6`) ke Bab 2 (`2.9`)
- [ ] **T2.8 — Perbaiki `EAR` $\rightarrow$ `FSR` & Rumus `CQCR` di `3.4.1` / `3.6.1` (`E12`, `E13`)**
  - *Aksi:* Ubah metrik *Evidence Accuracy Rate (`EAR`)* menjadi **`FSR`** (*Fact Support Rate*), dan lengkapi pembilang `CQCR` menjadi $N_{\text{answerable and relevant}}$.
- [ ] **T2.9 — Isi Lengkap Sub-bab `3.6.1` s/d `3.6.7` Mengikuti `2.9` (`E14`, `E16`)**
  - `3.6.1` Evaluasi Knowledge Graph (`SVR`, `FSR`, `CQCR`, `ER`).
  - `3.6.2` Evaluasi Model VLM (Baseline vs LoRA; `Macro-F1`, `Exact Match Ratio`, `JSON Validity Rate`).
  - `3.6.3` Evaluasi Retrieval & Normalisasi Gejala LLM (*Candidate Recall@K*, *SIR*, *HR*, dll. sesuai hasil `T1.1`).
  - `3.6.4`–`3.6.5` *(Rapikan penomoran `3.6.1–3.6.7` agar urut dan tidak ada nomor kosong)*.
  - `3.6.6` Evaluasi End-to-End Dokter Hewan: Protokol **4 aspek** (*ketepatan, relevansi, keamanan, kelayakan tindak lanjut*) dengan **skala ordinal 4 tingkat** + ***critical error checklist*** sesuai `2.9.3`.
  - `3.6.7` *Ablation Study*: Perbaiki narasi `3.1` (bukan sekadar ablasi *"modalitas"*) dan isi `3.6.7` untuk menguji **5 komponen** sesuai `2.9.4` (Domain KG, Case KG, VLM, dense semantic retrieval, context fusion).

---

## Fase 3 (Penyesuaian Tinjauan Pustaka — Bab 2 $\rightarrow$ Bab 3 & Daftar Pustaka)

> **Mengapa ketiga?** Setelah Bab 3 valid & lengkap serta `2.9` terkunci, seluruh tinjauan pustaka (`2.1–2.7` dan `2.10`) disesuaikan agar 100% berakar pada sumber notebook dan selaras dengan Bab 3.

- [ ] **T3.1 — Bersihkan & Validasi Sitasi `2.1` s/d `2.2` (`E10`)**
  - *Aksi:* Ganti `Stewart-Brown (2024)` (`2.1.1`) dengan **Chapot et al. (2024)** & **Korver (2023)**; ganti sitasi penyakit luar (`El-Gazzar`, `Rautenschlein`, dll. di `2.1.2`) dengan **Liu et al. (2025)** *(serta catatan akses terbatas Merck/Manual Penyakit Unggas 2014)*; ganti `Matentzoglu (2025)` (`2.1.3`) dengan **Guo et al. (2025)** & **Zhang et al. (2026)**; ganti `Kostopoulos/Papadopoulos` (`2.1.5`) dengan **Suranta et al. (2024)**, **Veliyanti & Sasmoko (2023/2024)**, dan **Zhang et al. (2026)**; ganti sitasi multimodal luar di `2.2` dengan **Yang et al. (2025)** & **Zhang et al. (2026)**.
- [ ] **T3.2 — Validasi Sitasi `2.3` (VLM & LoRA) dan `2.4` (LLM) (`E8`, `E10`)**
  - *Aksi:* Gunakan **Liang et al. (2026)** untuk 3 komponen VLM di `2.3.1`, **Hu et al. (2022)** untuk LoRA di `2.3.2`, serta **Lewis et al. (2020)**, **Osipjan et al. (2025)**, **Zhang & Soh (2024)**, dan **Zhang et al. (2026)** untuk peran LLM sebagai ekstraktor & normalisator gejala di `2.4` (tanpa IndoBERT).
- [ ] **T3.3 — Perbaiki Sitasi `2.5` (Korpus) & `2.6` (Knowledge Graph) (`E9`, `E10`)**
  - *Aksi:* Ubah `Pearson et al. (2024)` $\rightarrow$ **Aromataris et al. (2024)** di `2.5`; ganti `Abu-Salih (2021)` / `Abu-Salih et al. (2023)` (konteks KG klinis) dan sitasi luar lainnya di `2.6` dengan **Hogan et al. (2021/2022)**, **Hofer et al. (2024)**, **Xu et al. (2023)**, dan **Zhang & Soh (2024)**.
- [ ] **T3.4 — Perbaiki Sitasi `2.7` (GraphRAG & Dual-Path Retrieval) (`E9`, `E10`)**
  - *Aksi:* Hapus `Peng et al.` (sesuai kesepakatan) dan `Abu-Salih et al. (2023)`/`Hersh (2024)`. Gunakan **Lewis et al. (2020)** & **Osipjan et al. (2025)** (`2.7.1`), **Chen et al. (2024)** + **Zhang et al. (2026)** (`2.7.2`), dan **Zhang et al. (2026)** (*MultiGraph-Vet*) sebagai acuan utama untuk `2.7.3` & `2.7.4`.
- [ ] **T3.5 — Tulis Ulang `2.10` (Penelitian Terdahulu & Posisi Penelitian) (`E8`, `E11`)**
  - *Aksi:* Hapus seluruh klaim **IndoBERT dan Multi-Task Learning (MTL)**; tampilkan penelitian dari sumber terverifikasi (termasuk **ChickVLM — He et al., 2026** dengan detail `Qwen2.5-VL-7B` + LoRA 3 tahap, **GraphRAG-Vet — Qu et al., 2026** dengan `Semantic-to-Cypher` + `BERT-base-uncased` NER + `Qwen-2-7B-Chat`, serta **MultiGraph-Vet — Zhang et al., 2026**) untuk memposisikan kebaruan penelitian Anda.

---

## Fase 4 (20% Penutup — Audit Silang & Pembaruan Daftar Pustaka)

- [ ] **T4.1 — Sinkronisasi Daftar Pustaka Akhir (`sumber.txt` vs Teks Bab 2 & Bab 3)**
  - *Aksi:* Pastikan seluruh sitasi yang dipertahankan (termasuk 9 kurasi baru + `ChickVLM` + `GraphRAG-Vet`) masuk ke daftar pustaka final, dan tidak ada sitasi yatim tersisa.
- [ ] **T4.2 — Audit Kepatuhan Akhir (*Zero Error Check*)**
  - *Aksi:* Cek ulang seluruh **16 ID Error Log (`E1`–`E16`)** untuk memastikan statusnya berubah menjadi **SELESAI / VALID**.

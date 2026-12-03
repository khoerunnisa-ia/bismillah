# Rencana Implementasi: Penyelarasan Bab 2 dan Bab 3

**Tanggal**: 2026-12-03  
**Sumber kebutuhan**: Permintaan pengguna dan temuan audit sebelumnya; tidak tersedia `spec.md` formal. ID REQ di bawah diturunkan dari kebutuhan tersebut untuk keterlacakan.

## Ringkasan

Rencana ini memperbaiki dan menyelaraskan naskah Bab 2 dan Bab 3 tanpa mengubah daftar pustaka final. Urutan kerja dimulai dengan mengunci evaluasi Bab 2.9, memvalidasi Bab 3 fase 2A–2C terhadap verbatim dan sumber final, menyelaraskan Bab 2 lainnya ke metodologi yang telah tervalidasi, lalu mengintegrasikan perubahan ke naskah utama. Seluruh tahap telah dilaksanakan setelah persetujuan pengguna; perubahan substantif dicatat dalam `perubahan.md`.

## Konteks Teknis

- **Jenis pekerjaan**: Penyuntingan dan integrasi naskah tugas akhir LaTeX.
- **Sumber utama**: Aturan v4, `formatting.md`, naskah revisi Bab 2, fragmen revisi Bab 3, berkas verifikasi verbatim, serta [daftar-pustaka-final-v3.bib](./daftar-pustaka-final-v3.bib).
- **Target berkas**: Fragmen di `file/revisi/`, naskah utama `file/bab2.tex` dan `file/bab3.tex`, serta log `perubahan.md`.
- **Validasi**: Audit isi dan sitasi per kalimat, pemeriksaan persamaan dan struktur LaTeX, peninjauan diff, serta kompilasi dengan mesin LaTeX yang mendukung Book Antiqua (XeLaTeX atau LuaLaTeX jika berkas utama memakai `fontspec`).
- **Batasan**: Daftar pustaka final tidak diubah; klaim tidak boleh melampaui bukti verbatim; metrik evaluasi Bab 3 harus mengikuti Bab 2.9; bahasa dan format mengikuti `skills/formatting.md`.

## Pemeriksaan Prinsip

- Tidak ditemukan berkas `constitution.md` tersendiri. Prinsip kerja mengikuti [aturan-peninjauan-bab2-bab3-v4.md](./aturan-peninjauan-bab2-bab3-v4.md) dan [formatting.md](./skills/formatting.md).
- Hierarki kebenaran dipertahankan: daftar pustaka dan verbatim memvalidasi klaim; Bab 2.9 menjadi acuan khusus evaluasi; Bab 3 yang telah tervalidasi menjadi acuan bagian non-evaluasi Bab 2.
- Tidak ada penambahan atau perubahan entri daftar pustaka.
- Pengguna telah menyetujui implementasi menyeluruh setelah penjelasan audit dan urutan pengerjaan diberikan; integrasi ke naskah utama telah dilakukan.

## Pedoman yang Diterapkan

- `skills/formatting.md`: Bahasa Indonesia ilmiah, konsistensi istilah dan struktur judul LaTeX, persamaan dalam lingkungan matematika, pencatatan perubahan bahasa/isi di `perubahan.md`, serta pemeriksaan kompilasi.
- Tidak ditemukan direktori `skills/guidelines/` yang berisi pedoman transformasi tambahan yang relevan.

## Tahapan Implementasi

### Tahap 1: Mengunci Acuan dan Batas Perubahan

#### Item 1.1: Menetapkan matriks sumber, isu, dan gerbang persetujuan
- **Requirement**: REQ-004, REQ-006
- **Masukan**: Aturan v4, `skills/formatting.md`, temuan audit, berkas revisi, verbatim, dan bib final.
- **Uraian**: Petakan setiap klaim atau perbaikan ke sumber yang berwenang. Tandai temuan yang tidak didukung sebagai hapus, ubah dengan sumber yang telah tersedia, atau minta konfirmasi bila bukti tidak cukup. Sajikan perubahan isi sebelum menerapkannya pada naskah utama.

**Tugas**
- [x] T001 [Plan:1.1] Petakan isu audit, sumber bukti, dan batas persetujuan untuk pekerjaan Bab 2/Bab 3 dengan mengacu pada `aturan-peninjauan-bab2-bab3-v4.md`, `skills/formatting.md`, fragmen di `file/revisi/`, berkas di `file/verbatim/`, dan `daftar-pustaka-final-v3.bib`.

### Tahap 2: Mengunci Evaluasi Bab 2.9

#### Item 2.1: Memperbaiki definisi dan notasi evaluasi
- **Requirement**: REQ-001, REQ-004
- **Masukan**: `file/revisi/bab2-lengkap-final.tex`, aturan v4, dan sumber yang telah diverifikasi.
- **Uraian**: Perbaiki penjelasan FSR agar tidak disamakan dengan precision ketika kategori `Insufficient Evidence` ikut dinilai; indekskan TP, FP, FN, dan F1 per kelas sebelum menghitung Macro-F1; pertahankan metrik evaluasi yang telah menjadi acuan, termasuk CR@K dan SIR; serta rapikan markup menjadi LaTeX yang sah. Jangan menambah ambang atau metrik yang tidak ditetapkan.

**Tugas**
- [x] T002 [Plan:2.1] Koreksi uraian FSR, notasi Macro-F1, formula retrieval, dan markup evaluasi pada `file/revisi/bab2-lengkap-final.tex`; pertahankan CR@K dan SIR sesuai rancangan, tanpa menyunting bib final.

### Tahap 3: Memvalidasi Metodologi Bab 3

#### Item 3.1: Memvalidasi fase 2A
- **Requirement**: REQ-002, REQ-004
- **Masukan**: `file/revisi/bab3-fase2a-revisi-sitasi-v2-final.tex` dan `file/verbatim/verifikasi-verbatim-fase2a.md`.
- **Uraian**: Verifikasi klaim dan sitasi tentang pemilihan penyakit, Knowledge Graph, dan konfigurasi VLM terhadap kutipan sumber. Pertahankan batas E0 (baseline pra-latih) dan E1 (LoRA) tanpa menambahkan kuantisasi atau klaim yang tidak didukung.

#### Item 3.2: Memvalidasi fase 2B
- **Requirement**: REQ-002, REQ-004
- **Masukan**: `file/revisi/bab3-fase2b-llm-dan-retrieval-v2-final.tex` dan `file/verbatim/verifikasi-verbatim-fase2b (1).md`.
- **Uraian**: Verifikasi uraian LLM, entity linking, retrieval, context fusion, dan gerbang keselamatan. Hapus pendekatan yang tidak lagi digunakan, termasuk IndoBERT, MTL, pipeline NLP terpisah, dan rujukan Peng et al.; pastikan klaim Dual-Path Retrieval dan keselamatan sesuai sumber tervalidasi Zhang et al. (2026).

#### Item 3.3: Menyelaraskan fase 2C dengan Bab 2.9
- **Requirement**: REQ-001, REQ-002, REQ-004
- **Masukan**: `file/revisi/bab3-fase2c-evaluasi-v2-final.tex`, `file/verbatim/verifikasi-verbatim-fase2c.md`, dan Bab 2.9 yang telah dikunci.
- **Uraian**: Selaraskan evaluasi fase 2C dengan desain Bab 2.9. Perbaiki FSR, pastikan metrik dan skenario konsisten, hapus atau dukung metrik waktu/memori GPU, dan verifikasi angka pembagian test set terhadap rancangan data aktual. Jika rancangan tidak menetapkan angka tersebut, jangan mengarang penggantinya.

**Tugas**
- [x] T003 [P] [Plan:3.1] Validasi dan koreksi fase 2A berdasarkan verbatim pada `file/verbatim/verifikasi-verbatim-fase2a.md` dan sumber yang ada di bib final; catat klaim yang dihapus atau diperbaiki pada `perubahan.md`.
- [x] T004 [P] [Plan:3.2] Validasi dan koreksi fase 2B berdasarkan `file/verbatim/verifikasi-verbatim-fase2b (1).md`; selaraskan pemrosesan teks dan retrieval dengan aturan v4 serta catat perubahan pada `perubahan.md`.
- [x] T005 [Plan:3.3] Selaraskan fase 2C dengan Bab 2.9 dan `file/verbatim/verifikasi-verbatim-fase2c.md`; koreksi FSR serta hapus metrik dan proporsi pembagian data yang belum dikonfirmasi.

### Tahap 4: Menyelaraskan Bagian Bab 2 Lainnya

#### Item 4.1: Menyelaraskan subbab 2.1–2.8
- **Requirement**: REQ-003, REQ-004
- **Masukan**: Bab 3 fase 2A–2B yang telah divalidasi, aturan v4, verbatim terkait, dan `file/revisi/bab2-lengkap-final.tex`.
- **Uraian**: Selaraskan uraian non-evaluasi Bab 2 dengan metodologi Bab 3 yang tervalidasi. Pertahankan klaim Korver yang didukung oleh bib v3; hapus rancangan dua LLM yang belum ditetapkan, klaim iterasi DSRM yang tidak terverifikasi, dan ketidaksesuaian rumus retrieval.

#### Item 4.2: Merampingkan subbab 2.10
- **Requirement**: REQ-003, REQ-004
- **Masukan**: `file/revisi/bab2-lengkap-final.tex`, aturan v4, Bab 3 tervalidasi, dan sumber yang tersedia.
- **Uraian**: Kurangi pengulangan tabel dan narasi hasil; hapus atau revisi klaim metode yang tidak didukung sumber atau tidak sesuai ruang lingkup aktif, termasuk pendekatan NLP yang telah dibatalkan.

**Tugas**
- [x] T006 [Plan:4.1] Selaraskan subbab 2.1–2.8 pada `file/revisi/bab2-lengkap-final.tex` dengan Bab 3 tervalidasi; pertahankan Korver karena tersedia di bib v3 dan hapus atau revisi klaim tanpa dukungan.
- [x] T007 [Plan:4.2] Rampingkan subbab 2.10 pada `file/revisi/bab2-lengkap-final.tex`; hilangkan pengulangan dan selaraskan pendekatan serta sitasi dengan ruang lingkup v4 dan Bab 3 tervalidasi.

### Tahap 5: Integrasi dan Validasi Naskah

#### Item 5.1: Mengintegrasikan perubahan yang disetujui
- **Requirement**: REQ-004, REQ-005, REQ-006
- **Masukan**: Fragmen revisi Bab 2 dan Bab 3 yang telah disetujui.
- **Uraian**: Integrasikan isi final ke `file/bab2.tex` dan `file/bab3.tex`; pertahankan urutan subbab dan pola heading yang digunakan naskah utama. Daftar pustaka v3 tidak diubah.

#### Item 5.2: Mencatat perubahan dan memvalidasi hasil
- **Requirement**: REQ-005
- **Masukan**: Diff final dan proyek LaTeX.
- **Uraian**: Lengkapi `perubahan.md` untuk perubahan isi, bahasa, sitasi, persamaan, dan formatting. Periksa sitasi per kalimat, markup LaTeX, konsistensi notasi, dan status kompilasi; laporkan peringatan yang belum terselesaikan.

**Tugas**
- [x] T008 [Plan:5.1] Integrasikan revisi yang disetujui ke `file/bab2.tex` dan `file/bab3.tex`; samakan struktur heading dan pastikan `daftar-pustaka-final-v3.bib` tidak berubah.
- [x] T009 [Plan:5.2] Lengkapi `perubahan.md`, tinjau sitasi/persamaan/format, kompilasi kedua naskah dengan XeLaTeX, dan catat hasilnya.

## Struktur Berkas

```text
writing/
├── plan.md
├── task.md
├── perubahan.md
├── daftar-pustaka-final-v3.bib          # acuan aktif; tidak diubah
├── file/
│   ├── bab2.tex                          # terintegrasi melalui bab2-lengkap-final.tex
│   ├── bab3.tex                          # naskah utama yang telah diringkas dan diselaraskan
│   ├── revisi/
│   │   ├── bab2-lengkap-final.tex
│   │   ├── bab3-fase2a-revisi-sitasi-v2-final.tex
│   │   ├── bab3-fase2b-llm-dan-retrieval-v2-final.tex
│   │   └── bab3-fase2c-evaluasi-v2-final.tex
│   └── verbatim/
│       ├── verifikasi-verbatim-fase2a.md
│       ├── verifikasi-verbatim-fase2b (1).md
│       └── verifikasi-verbatim-fase2c.md
└── checkpoints/
    ├── spec-to-plan.yaml
    └── plan-to-tasks.yaml
```

## Strategi Validasi

1. Pastikan setiap klaim bersumber memiliki verbatim yang sesuai dan sitasi pada kalimat yang memuat klaim tersebut.
2. Pastikan tidak ada sitasi yang tidak tersedia dalam bib final; bib tidak diubah.
3. Periksa definisi FSR, notasi per kelas untuk Macro-F1, dan kesesuaian CR@K/SIR antara Bab 2.9 dan Bab 3.6.
4. Periksa konsistensi metode aktif: tanpa IndoBERT, MTL, pipeline NLP terpisah, atau kuantisasi; pemrosesan teks berbasis LLM dan konfigurasi VLM E0/E1 sesuai ruang lingkup.
5. Periksa konsistensi heading, ejaan, struktur matematika LaTeX, dan catatan perubahan.
6. Tinjau diff; kompilasi dengan XeLaTeX atau LuaLaTeX bila tersedia. Kriteria lulus: tidak ada klaim yang melanggar hierarki sumber, tidak ada perubahan bib, dan tidak ada galat kompilasi baru.

## Pemetaan Requirement

| REQ ID | Deskripsi | Item Rencana | Bukti Implementasi |
|---|---|---|---|
| REQ-001 | Membetulkan evaluasi Bab 2.9 dan menyelaraskan evaluasi Bab 3 dengan definisi serta metriknya. | 2.1, 3.3 | `file/revisi/bab2-lengkap-final.tex`, `file/revisi/bab3-fase2c-evaluasi-v2-final.tex` |
| REQ-002 | Memvalidasi metodologi Bab 3 fase 2A–2C terhadap verbatim dan sumber final. | 3.1, 3.2, 3.3 | Tiga fragmen fase Bab 3 dan berkas verbatim terkait |
| REQ-003 | Menyelaraskan Bab 2 bagian 2.1–2.8 dan 2.10 dengan metodologi tervalidasi serta mengurangi redundansi. | 4.1, 4.2 | `file/revisi/bab2-lengkap-final.tex` |
| REQ-004 | Menjaga hierarki sumber, sitasi yang dapat diverifikasi, dan bib final tanpa perubahan. | 1.1, 2.1, 3.1, 3.2, 3.3, 4.1, 4.2, 5.1 | Fragmen Bab 2/Bab 3, verbatim, `daftar-pustaka-final-v3.bib` |
| REQ-005 | Menerapkan format LaTeX dan bahasa ilmiah, mencatat perubahan, serta memvalidasi kompilasi. | 5.1, 5.2 | `file/bab2.tex`, `file/bab3.tex`, `perubahan.md`, hasil kompilasi |
| REQ-006 | Menjelaskan perubahan substantif dan menunggu persetujuan sebelum menyunting naskah utama. | 1.1, 5.1 | Matriks perubahan, persetujuan pengguna, `perubahan.md` |

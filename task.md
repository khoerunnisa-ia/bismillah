# Daftar Tugas: Penyelarasan Bab 2 dan Bab 3

> **Acuan**: [plan.md](./plan.md), aturan v4, `skills/formatting.md`, dan [daftar-pustaka-final-v3.bib](./daftar-pustaka-final-v3.bib).  
> **Status**: Seluruh revisi dan integrasi telah dilaksanakan setelah persetujuan pengguna. ID REQ diturunkan dari permintaan dan temuan audit karena tidak ada `spec.md` formal.

## Tahap 1 — Acuan dan Batas Perubahan

- [x] T001 [Plan:1.1] Petakan isu audit, sumber bukti, dan batas persetujuan untuk pekerjaan Bab 2/Bab 3 dengan mengacu pada `aturan-peninjauan-bab2-bab3-v4.md`, `skills/formatting.md`, fragmen di `file/revisi/`, berkas di `file/verbatim/`, dan `daftar-pustaka-final-v3.bib`.

## Tahap 2 — Evaluasi Bab 2.9

- [x] T002 [Plan:2.1] Koreksi uraian FSR, notasi Macro-F1, formula retrieval, dan markup evaluasi pada `file/revisi/bab2-lengkap-final.tex`; pertahankan CR@K dan SIR sesuai rancangan, tanpa menyunting bib final.

## Tahap 3 — Validasi Bab 3

- [x] T003 [P] [Plan:3.1] Validasi dan koreksi fase 2A berdasarkan verbatim pada `file/verbatim/verifikasi-verbatim-fase2a.md` dan sumber yang ada di bib final; catat klaim yang dihapus atau diperbaiki pada `perubahan.md`.
- [x] T004 [P] [Plan:3.2] Validasi dan koreksi fase 2B berdasarkan `file/verbatim/verifikasi-verbatim-fase2b (1).md`; selaraskan pemrosesan teks dan retrieval dengan aturan v4 serta catat perubahan pada `perubahan.md`.
- [x] T005 [Plan:3.3] Selaraskan fase 2C dengan Bab 2.9 dan `file/verbatim/verifikasi-verbatim-fase2c.md`; koreksi FSR serta hapus metrik dan proporsi pembagian data yang belum dikonfirmasi.

## Tahap 4 — Penyelarasan Bab 2

- [x] T006 [Plan:4.1] Selaraskan subbab 2.1–2.8 pada `file/revisi/bab2-lengkap-final.tex` dengan Bab 3 tervalidasi; pertahankan Korver karena tersedia dalam bib v3 dan hapus atau revisi klaim tanpa dukungan.
- [x] T007 [Plan:4.2] Rampingkan subbab 2.10 pada `file/revisi/bab2-lengkap-final.tex`; hilangkan pengulangan dan selaraskan pendekatan serta sitasi dengan ruang lingkup v4 dan Bab 3 tervalidasi.

## Tahap 5 — Integrasi dan Validasi

- [x] T008 [Plan:5.1] Integrasikan revisi yang telah disetujui ke `file/bab2.tex` dan `file/bab3.tex`; samakan struktur heading dan pastikan `daftar-pustaka-final-v3.bib` tidak berubah.
- [x] T009 [Plan:5.2] Lengkapi `perubahan.md`, tinjau konsistensi sitasi/persamaan/format, lalu kompilasi kedua naskah dengan XeLaTeX dan catat hasilnya.

## Urutan dan Ketergantungan

- T001 menjadi prasyarat seluruh pekerjaan.
- T002 mengunci sumber kebenaran evaluasi sebelum T005.
- T003 dan T004 dapat dikerjakan paralel setelah T001 karena menyentuh fragmen fase yang berbeda.
- T005 bergantung pada T002; validasi verbatim fase 2C tetap wajib.
- T006 dan T007 menunggu validasi Bab 3 yang relevan (T003/T004).
- T008 menunggu T002–T007; persetujuan pengguna telah diberikan.
- T009 menunggu integrasi T008.

## Kriteria Selesai

- Evaluasi Bab 2.9 dan Bab 3.6 konsisten, termasuk penjelasan FSR dan Macro-F1.
- Klaim metodologi yang dipertahankan didukung verbatim dan sumber dalam bib final.
- Bab 2 non-evaluasi mengikuti Bab 3 yang telah divalidasi; subbab 2.10 tidak mengulang uraian secara berlebihan.
- Tidak ada perubahan pada `daftar-pustaka-final-v3.bib`.
- Semua perubahan isi/bahasa/format tercatat di `perubahan.md`; naskah utama telah disunting setelah persetujuan pengguna; hasil kompilasi dilaporkan.

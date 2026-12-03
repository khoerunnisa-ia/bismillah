# Catatan Perubahan

Dokumen: `file/Proposal (4).tex`  
Tanggal: 3 Desember 2026

## Koreksi bahasa dan teks

| Bagian | Sebelum | Sesudah | Alasan |
|---|---|---|---|
| 2.1.1 Ayam Petelur | `mempengaruhi` | `memengaruhi` | Menyesuaikan bentuk baku menurut ejaan Bahasa Indonesia. |
| 2.1.2 Penyakit Target | `penyebaran ant ayam` | `penyebaran antarayam` | Memperbaiki pemisahan bentuk terikat `antar-`. |
| 2.1.3 Fenotipe dan Gejala Klinis | `dimana karakteristik tersebut` | `di mana karakteristik tersebut` | Memisahkan kata depan `di` dari kata tanya. |
| 2.3 VLM | `Vision Language Mode` | `Vision Language Model` | Memperbaiki salah ketik istilah pada judul. |
| 2.3 VLM | `visual questioning answering` | `visual question answering` | Memperbaiki istilah teknis bahasa Inggris. |
| 2.6.4 Knowledge Graph Berbasis Domain | `Penalaran untuk pencarian penyakit, menuntut` | `Penalaran untuk pencarian penyakit menuntut` | Menghapus koma yang memisahkan subjek dan predikat. |
| 2.9.3 Evaluasi Sistem End-to-End | `penyataan diagnosis definitif` | `pernyataan diagnosis definitif` | Memperbaiki salah ketik. |
| 2.10 Penelitian Terdahulu | `...pemrosesan bahasa alami menggunakan IndoBERT dan Multi-Task Learning tersebut dianalisis...` dan fragmen terpisah `, serta normalisasi entitas lintas bahasa. Penelitian-penelitian` | `...pemrosesan bahasa alami menggunakan IndoBERT dan Multi-Task Learning, serta normalisasi entitas lintas bahasa. Penelitian-penelitian tersebut dianalisis...` | Merangkai kembali kalimat yang terpotong dan memperbaiki tanda baca tanpa menambah topik. |

## Struktur dan tata letak

- Mengganti `\title`, `\author`, dan `\maketitle` yang sebelumnya menempatkan isi paragraf sebagai metadata, dengan judul bagian 2.1.1 dan 2.1.2. Teks metadata dipindahkan ke bagian yang sesuai.
- Mengubah judul teks biasa menjadi perintah `\section*`, `\subsection*`, atau `\subsubsection*` sesuai hierarki; tanda bintang mencegah nomor otomatis berulang di depan nomor manual.
- Menyelaraskan nomor subbagian Knowledge Graph dari 2.2–2.4 menjadi 2.6.2–2.6.4 agar mengikuti bagian 2.6.
- Menggabungkan judul GraphRAG yang sebelumnya terpisah menjadi `2.7 Graph Retrieval-Augmented Generation (GraphRAG)` dan menggabungkan kata `Retrieval` ke judul 2.7.4.
- Mengubah daftar frekuensi penyakit menjadi tabel LaTeX. Nama penyakit, jumlah 149/108/91/90/57, peringkat 1–5, total 495, periode data, dan sumber dipertahankan.
- Menyusun ulang isi penelitian terdahulu ke dalam tabel tiga kolom. Nama studi, metode, hasil, adaptasi, serta sitasi yang tersedia dipertahankan; fragmen yang terpisah dirangkai kembali ke baris yang sesuai.
- Nomor 2.3.1 tidak ditambahkan karena sumber tidak menyediakan judul/subbagian terpisah untuk nomor tersebut. Uraian VLM tetap berada di bawah 2.3 dan adaptasi LoRA tetap bernomor 2.3.2.
- Pengantar 2.10 menyebut IndoBERT, Multi-Task Learning, dan normalisasi entitas lintas bahasa, tetapi tabel sumber tidak memuat baris penelitian dengan metode/hasil yang dapat dipastikan untuk topik-topik itu. Baris baru tidak dibuat agar tidak mengarang isi.

## Persamaan

Persamaan yang sebelumnya bercampur antara notasi berulang, teks mentah, dan perintah LaTeX yang ter-escape ditata ulang sebagai persamaan LaTeX. Notasi yang dirapikan meliputi:

- representasi graf \(G=(V,R,F)\), triple \(f=(h,r,t)\), atribut \(P(v)\), serta skema ontologi \(O=(C,R,D,A)\);
- batasan kelas/domain/range dan pemetaan provenance \(\pi:F\to S\times L\);
- persamaan LoRA, cosine similarity, dan skor rule-guided;
- metrik FSR, CQCR, ER, precision, recall, F1, dan Macro-F1.

Rumus skor rule-guided ditulis sebagai \(\operatorname{Score}(d)=\sum_{k\in K}[\alpha I_s(k,d)+\beta I_s(k,d)I_a(k,d)]\), mengikuti keterangan bahwa kecocokan lokasi menambah skor hanya jika gejala terkait juga cocok.

## Pengaturan dokumen

- Mengatur ukuran A5, margin dalam 2,5 cm, margin luar 2 cm, atas 2,5 cm, bawah 2 cm, serta pencetakan dua sisi.
- Mengatur ukuran huruf Book Antiqua 10 pt, spasi isi 1,15, dan judul dengan ukuran 10 pt.
- Mengaktifkan pola pemenggalan kata Bahasa Indonesia serta `\emergencystretch` untuk mengurangi baris yang melampaui margin.
- Menambahkan lingkungan `kutipanpanjang` untuk kutipan yang lebih dari empat baris agar dapat ditulis satu spasi.
- Menggunakan `fontspec`; dokumen perlu dikompilasi dengan XeLaTeX atau LuaLaTeX dan memerlukan Book Antiqua yang tersedia pada sistem.

## Batas verifikasi

Tidak ada klaim, angka hasil, atau sitasi yang sengaja diubah. Namun, jumlah karakter berkas sumber tidak dipertahankan karena perintah tata letak ditambahkan dan duplikasi/teks rusak pada notasi rumus serta tabel dinormalisasi. Jumlah karakter teks isi sebelum dan sesudah belum dibandingkan secara otomatis.

MiKTeX 25.12 dipasang setelah persetujuan pengguna. Build LaTeX Workshop dengan resep bawaan gagal karena `latexmk` tidak ditemukan pada PATH (`spawn latexmk ENOENT`); menjalankan `latexmk` langsung juga memerlukan Perl yang belum tersedia. Kompilasi langsung menggunakan XeLaTeX berhasil menghasilkan PDF 38 halaman di `file/Proposal (4).pdf`.

Log final tidak menunjukkan kotak teks yang melampaui margin, tetapi masih mencatat kotak `Underfull` dan dua pesan `ignored error: Infinite glue shrinkage` saat halaman akhir diproses. PDF berhasil ditulis dengan exit code 0; tata letak halaman akhir sebaiknya tetap diperiksa pada pratinjau.

## Revisi berkas Bab 3 fase 2A

Dokumen: `file/revisi/bab3-fase2a-revisi-sitasi-v2-final.tex`  
Tanggal: 3 Desember 2026

| Bagian | Sebelum | Sesudah | Alasan |
|---|---|---|---|
| 3.3.2 Justifikasi penyakit | Angka rekap Ceva digunakan sebagai dasar pemilihan penyakit tanpa keterangan keterbatasan; paragraf juga menyebut WOAH, FAO, dan Merck sebagai rujukan rubrik. | Angka Ceva tetap dicantumkan sebagai rekapitulasi peneliti, dengan keterangan bahwa data belum diverifikasi langsung dan bukan estimasi prevalensi. Penyebutan WOAH, FAO, dan Merck dihapus. | Verbatim fase 2A menyatakan akses sumber Ceva terbatas dan portal organisasi tersebut belum dilampirkan sebagai sumber terverifikasi. |
| 3.4.1/3.4.2 Konstruksi KG | Materi konstruksi KG ditempatkan sebagai “Tahap 3” sekaligus dikaitkan dengan 3.4.2, sehingga penempatan berpotensi berulang. | Materi diringkas menjadi satu bagian `3.4.2 Perancangan Knowledge Graph`. | Struktur Bab 3 yang ada sudah menempatkan pengumpulan/pengolahan data di 3.4.1 dan menyediakan 3.4.2 untuk perancangan KG. |
| 3.4.2 Konstruksi KG | Lima langkah rinci, termasuk dua LLM, repositori kandidat, 12 predikat, pencocokan triple eksak, dan uraian berulang tentang provenance serta evaluasi. | Uraian dipadatkan menjadi pemisahan Domain KG/Case KG, alur kanonisasi, representasi fakta, dan keterlacakan sumber. Rincian evaluasi dirujuk ke 3.6.1 dan Bab 2.9.1. | Detail implementasi yang belum ditetapkan pada sumber terverifikasi dan tidak diperlukan untuk ringkasan metodologi dihilangkan; evaluasi tetap dijelaskan pada bagian khususnya. |
| Evaluasi FSR | FSR dijelaskan sebagai konsep yang sejalan dengan `precision`. | Definisi dan rumus FSR dihapus dari bagian konstruksi KG; evaluasi dirujuk ke Bab 2.9.1 dan Bab 3.6.1. | Bab 2.9.1 menjelaskan bahwa FSR tidak disamakan dengan `precision`, terutama karena kategori `Insufficient Evidence`. |
| 3.4.4 VLM | Bagian mengulang rumus dan uraian Macro-F1, Exact Match Ratio, serta JSON Validity Rate yang sudah menjadi materi evaluasi. | Bagian mempertahankan konfigurasi LoRA, E0/E1, dan format keluaran JSON; metrik evaluasi dirujuk ke Bab 2.9.2 dan Bab 3.6.2. | Menghindari pengulangan serta menjaga Bab 3.6 selaras dengan sumber kebenaran evaluasi Bab 2.9. |
| Format LaTeX dan bahasa | Judul 3.4.4 berupa subsubsection, sementara struktur Bab 3 menggunakan subsection bernomor manual; terdapat catatan kerja di dalam fragmen. | Judul diselaraskan menjadi `\subsection*{3.4.4 Perancangan VLM}` dan catatan kerja dihapus. Istilah serta kalimat dipadatkan. | Menjaga hierarki judul konsisten dan menghilangkan materi editorial yang bukan isi naskah. |

Tidak ada perubahan pada `daftar-pustaka-final-v3.bib`. Fragmen fase 2A tidak dikompilasi tersendiri karena bukan dokumen LaTeX lengkap; pemeriksaan dilakukan pada struktur, persamaan, dan kecocokan sitasi terhadap daftar pustaka serta verbatim yang tersedia.

## Revisi berkas Bab 3 fase 2B

Dokumen: `file/revisi/bab3-fase2b-llm-dan-retrieval-v2-final.tex`  
Tanggal: 3 Desember 2026

| Bagian | Sebelum | Sesudah | Alasan |
|---|---|---|---|
| 3.1 Metode Penelitian | Judul menggunakan `\subsection` meski Bab 3 memakai `\section*{3.1 ...}`; ada komentar kerja tentang penggantian poin DSRM. | Judul diselaraskan menjadi `\section*{3.1 Metode Penelitian}` dan komentar kerja dihapus. Ringkasan metode dibatasi pada enam aktivitas DSRM dan komponen sistem. | Menyamakan hierarki dengan Bab 3 aktif dan menghapus instruksi editorial dari fragmen naskah. |
| 3.3.3 Kriteria Keberhasilan | E1 dinyatakan “menunjukkan peningkatan” dan keluaran end-to-end diharapkan “memperoleh penilaian memadai”, tanpa ambang yang disepakati. | Kriteria menyebut metrik/prosedur yang digunakan dan menyatakan hasil dilaporkan tanpa ambang numerik yang ditetapkan sebelumnya; peningkatan E1 tidak diasumsikan. | Membedakan rancangan pengukuran dari hasil yang belum diperoleh serta mengikuti keputusan bahwa ambang numerik tidak ditetapkan. |
| 3.4.3 Ekstraksi teks | Tiga kategori panjang mencakup ekstraksi sinyal niat/anomali oleh modul LLM, dengan risiko terbaca sebagai klasifikasi niat terpisah. | Uraian diringkas pada ekstraksi gejala/konteks dan normalisasi; pemeriksaan instruksi berisiko ditempatkan pada gerbang keamanan, tanpa pengklasifikasi niat terpisah. | Menjaga kesesuaian dengan aturan v4: pemrosesan teks berbasis LLM dan tidak ada modul NLP atau klasifikasi niat terpisah. |
| 3.4.5–3.4.7 | Entity linking, penanganan konflik, dan query representation dijelaskan panjang dengan beberapa klaim sumber yang melampaui kutipan yang tersedia. | Bagian dipadatkan menjadi pemetaan ke entitas kanonis, pemeriksaan keselamatan, dan kueri Cypher; klaim sumber dibatasi pada isi verbatim. | Mengurangi pengulangan serta menjaga batas antara metode sumber dan rancangan penelitian. |
| 3.4.6 Gerbang konsistensi | Empat jenis konflik dan respons fail-safe dijabarkan berulang dengan banyak rincian. | Rumus indikator dan empat kategori konflik dipertahankan secara ringkas; ditegaskan bahwa pemeriksaan merupakan bagian gerbang, bukan classifier terpisah. | Mempertahankan mekanisme keselamatan yang relevan sambil mengurangi rincian yang berulang. |
| 3.4.8 Dual-Path Retrieval | Jalur retrieval memuat dimensi embedding 1024 yang tidak tercantum dalam verbatim, disertai uraian kemampuan model yang panjang. | Dimensi 1024 dihapus; kemampuan multibahasa BGE-M3, indeks HNSW, cosine similarity, dan rumus rule-guided yang tercatat dalam verbatim dipertahankan. | Membatasi klaim pada bahan terverifikasi dan mengurangi rincian implementasi yang tidak diperlukan. |
| 3.4.9 Context Fusion | Tujuan prompt dinyatakan “menghilangkan risiko halusinasi”. | Pernyataan diubah menjadi pembatasan generasi berdasarkan konteks terambil dan penolakan ketika bukti tidak mencukupi. | Menghindari klaim absolut yang tidak dijamin sumber; tetap mengikuti mekanisme *hard-constraint* pada verbatim Qu et al. (2026). |
| 3.4.10 Integrasi | Tiga fase mengulang rincian modul dan sitasi yang sudah dijelaskan pada subbagian sebelumnya. | Alur dipadatkan menjadi penerimaan/pemeriksaan masukan, linking/retrieval, lalu fusi konteks/generasi keluaran. | Mengurangi duplikasi dan mempertahankan alur end-to-end yang diperlukan. |
| Format dan struktur | Judul 3.1, 3.3.3, dan 3.4.3–3.4.10 tidak konsisten dengan struktur bernomor manual pada Bab 3. | Judul diselaraskan dengan perintah `\section*{...}`/`\subsection*{...}` yang digunakan pada naskah aktif; notasi persamaan ditata dalam lingkungan `equation`. | Menjaga hierarki LaTeX dan konsistensi penomoran. |

**Tindak lanjut:** Rumus \textit{rule-guided matching} pada bagian 3.4.8 mengikuti formula Zhang et al. (2026) yang tercatat dalam verbatim, sedangkan Bab 2 Subbab 2.7.3 saat ini memakai formula berbeda. Bab 2 tidak diubah dalam pekerjaan ini; keselarasan perlu ditangani setelah metodologi Bab 3 dikunci. Daftar pustaka final tidak diubah. Fragmen fase 2B tidak dikompilasi tersendiri karena bukan dokumen LaTeX lengkap.

## Integrasi dan Penyelarasan Bab 2–3 dengan Daftar Pustaka v3

Dokumen acuan aktif: `daftar-pustaka-final-v3.bib`. Berkas daftar pustaka tidak diubah. Korver (2023) dipertahankan karena entri `korver2023poultry` tersedia pada versi v3.

### Bab 2

| Bagian | Sebelum | Sesudah | Alasan |
|---|---|---|---|
| Integrasi `bab2.tex` | Naskah utama berisi versi lama dengan beberapa sitasi yang tidak terdapat dalam bib v3 dan rincian yang tidak sesuai ruang lingkup aktif. | `bab2.tex` memuat pengaturan dokumen dan mengintegrasikan keseluruhan isi dari `file/revisi/bab2-lengkap-final.tex`; urutan subbab 2.1–2.10 diberi nomor sesuai Bab 2. | Menjadikan draf lengkap yang telah diselaraskan sebagai satu sumber isi dan menghindari duplikasi dua versi Bab 2. |
| Penomoran dan format | Heading otomatis tidak menampilkan nomor; persamaan dan tabel menggunakan nomor tanpa nomor bab. | Heading tampil sebagai 2.1–2.10 beserta subbagiannya; persamaan dan tabel mengikuti nomor Bab 2, serta kolom tabel frekuensi dirapikan. | Memastikan format aktual pada PDF sesuai hierarki bab dan keterbacaan tabel. |
| 2.1 | Sitasi Korver dianggap tidak tersedia dalam audit berbasis bib v2. | Klaim Korver dipertahankan karena sudah tercantum dalam bib v3; angka rekap Ceva tetap dinyatakan sebagai proporsi laporan, bukan prevalensi nasional. | Menggunakan acuan bibliografi aktif dan mempertahankan batas interpretasi data. |
| 2.4 dan 2.6 | Uraian pemrosesan teks dan konstruksi KG memuat pendekatan atau rincian yang tidak lagi dipakai, termasuk ekstraksi niat berisiko sebagai tugas terpisah dan dua LLM independen. | Pemrosesan teks dijelaskan sebagai normalisasi berbasis LLM, sedangkan pemeriksaan masukan berisiko ditempatkan pada gerbang keamanan. Akuisisi KG diringkas menjadi ekstraksi klaim dan pemetaan ke skema kanonis. | Menyelaraskan landasan teori dengan Bab 3 dan aturan v4 tanpa menambah modul yang tidak dirancang. |
| 2.7.1–2.7.4 | Terdapat sitasi Peng, Zhao, Abu-Salih, dan Hersh yang tidak tersedia dalam bib v3, serta rumus pencocokan berbeda dari fase 2B. | Uraian GraphRAG dan retrieval menggunakan sumber yang tersedia di v3. Formula rule-guided matching diselaraskan dengan Zhang et al. (2026), meliputi fitur gejala, nama/alias, deskripsi, dan penanganan atribut kosong melalui `coalesce`. | Menjaga validitas sitasi dan konsistensi formula antara Bab 2 dan Bab 3. Skor dijelaskan sebagai pemeringkatan kandidat, bukan probabilitas klinis. |
| 2.8 | Uraian DSRM menyatakan proses iteratif dan titik awal yang bervariasi tanpa dukungan verbatim yang tersedia. | Uraian dibatasi pada enam aktivitas DSRM yang terverifikasi. | Menghapus klaim metodologis yang tidak didukung sumber. |
| 2.9.1–2.9.2 | FSR dikaitkan dengan `precision`; rumus Macro-F1 tidak memakai indeks per kelas dan persamaan terlalu lebar. | FSR didefinisikan sebagai proporsi fakta didukung di antara fakta yang ditinjau; Macro-F1 dirumuskan dari precision, recall, dan F1 per kelas. | Penyebut FSR mencakup fakta bertentangan atau tanpa bukti cukup; notasi per kelas diperlukan untuk macro-averaging. |
| 2.9.4 | Empat dimensi penilaian memakai markup tebal Markdown. | Markup diganti dengan `\textbf{}` LaTeX. | Menyesuaikan format dokumen LaTeX. |
| 2.10 | Tabel penelitian terdahulu diikuti narasi yang mengulang banyak metode dan hasil, termasuk materi NLP yang tidak lagi digunakan. | Tinjauan dipadatkan menjadi tiga paragraf yang merangkum sistem pakar, visi komputer/multimodal/VLM, konstruksi KG/GraphRAG, dan posisi penelitian ini. | Mengurangi pengulangan serta menghapus IndoBERT, MTL, dan klaim yang tidak didukung bib v3. |

### Bab 3

| Bagian | Sebelum | Sesudah | Alasan |
|---|---|---|---|
| Naskah utama | `bab3.tex` memuat sekitar 1.900 baris dengan uraian berulang, bagian tersusun tidak berurutan, klaim IndoBERT/MTL, rincian implementasi belum terverifikasi, instruksi editorial, dan pertanyaan kerja. | Naskah disusun ulang secara ringkas menurut DSRM dari 3.1 sampai 3.7 dan menggunakan isi yang tervalidasi pada fase 2A–2C. | Menghilangkan materi lama/editorial dan menjaga alur metodologi tetap jelas. |
| 3.1–3.3 | Tujuan sistem menyebut IndoBERT dan mencampur kriteria penerimaan yang belum memiliki ambang dengan metode evaluasi. | Arsitektur menyebut VLM, LLM, KG, Dual-Path Retrieval, dan gerbang konsistensi; kriteria keberhasilan merujuk metrik Bab 2.9 tanpa menjanjikan peningkatan atau ambang sebelum pengujian. | Menyesuaikan ruang lingkup aktif dan membedakan rancangan evaluasi dari hasil yang belum diperoleh. |
| 3.4.1 Pemilihan target | Kriteria pemilihan dan status rekap Ceva belum dijelaskan secara hati-hati. | Kriteria pemilihan diringkas dan direlasikan dengan pembahasan prioritisasi patogen; rekap Ceva disebut belum diverifikasi langsung dan bukan estimasi prevalensi atau label anotasi. | Menempatkan dasar pemilihan penyakit pada bagian pengumpulan dan pengolahan data, dengan batas interpretasi sumber yang jelas. |
| 3.4.1 | Draf mencantumkan sejumlah sumber, angka pembagian 70:15:15, rincian pelatihan, dan aturan yang belum dikonfirmasi. | Data teks dan citra beserta skema labelnya dijelaskan; proporsi split tidak ditetapkan. Rekap Ceva dibatasi sebagai konteks pemilihan target, bukan label atau prevalensi. | Tidak mengarang angka dan membuat bentuk anotasi multimodal lebih jelas. |
| 3.4.2–3.4.5 | Rincian konstruksi graf, entity linking, dan pemrosesan teks memuat tahapan berulang atau modul yang tidak digunakan. | Bagian diringkas pada EDC, pemisahan Domain KG/Case KG, provenance, ekstraksi LLM, dan pemetaan entitas kanonis. | Mempertahankan metode inti yang didukung fragmen dan verbatim sambil menghapus IndoBERT/NER terpisah serta ekstraksi dua LLM. |
| 3.4.6–3.4.10 | Istilah gerbang, query, retrieval, dan generasi jawaban berulang; rumus retrieval tidak konsisten dengan Bab 2. | Alur dipadatkan menjadi pemeriksaan konflik, kueri graf, Dual-Path Retrieval dengan formula yang sama seperti Bab 2, fusi konteks, dan generasi terkendala. | Menjaga konsistensi arsitektur, formula, serta batas keselamatan. |
| 3.5 dan diagram DSRM | Skenario demonstrasi sebelumnya hanya berupa judul; alur diagram tidak dijelaskan sebagai keputusan bercabang. | Empat skenario diringkas: teks, citra, multimodal, dan konflik/ketidakpastian. Keterangan diagram menjelaskan cabang “Ya” menuju komunikasi dan “Tidak” kembali ke desain/pengembangan. | Menjelaskan alur penggunaan serta percabangan evaluasi tanpa menambah tahap DSRM baru. |
| 3.6.1–3.6.5 | FSR disamakan dengan precision; evaluasi mencantumkan test set 15%, metrik atribut, waktu inferensi, memori GPU, dan klaim bahwa daftar ablation mengikuti MultiGraph-Vet. | FSR mengikuti definisi Bab 2.9.1; E0/E1 dinilai dengan Macro-F1, Exact Match Ratio, dan JSON Validity Rate; angka split serta metrik waktu/GPU dihapus. Daftar ablation ditegaskan sebagai rancangan penelitian ini dan CR@K/SIR diterapkan pada subset kasus yang sesuai. | Menyamakan Bab 3.6 dengan Bab 2.9, menghindari rincian yang belum dikonfirmasi, serta tidak menyamakan daftar komponen penelitian dengan studi sumber. |
| Format | Terdapat judul tidak berurutan, markup rusak, persamaan melebar, dan catatan editorial yang tertinggal. | Struktur heading 3.1–3.7 dirapikan; persamaan dipisah ke beberapa baris dan catatan editorial dihapus. | Meningkatkan keterbacaan dan mencegah teks atau rumus keluar dari margin. |

### Validasi dan batas yang masih perlu dipastikan

- `bab2.tex` dan `bab3.tex` berhasil dikompilasi dua kali dengan XeLaTeX dan Book Antiqua. Pemeriksaan teks hasil PDF mengonfirmasi heading 2.1, 2.1.1, 2.9, 2.10, serta 3.1; penomoran tabel 2.1 dan persamaan (2.1) juga tampil sesuai Bab 2.

- Tidak ada galat kompilasi, referensi tidak terdefinisi, atau peringatan `Overfull \hbox`. Masih ada beberapa peringatan `Underfull \hbox` pada Bab 2 dan satu pada Bab 3; peringatan tersebut tidak menghentikan kompilasi. PDF Bab 3 telah diekstrak setelah kompilasi selesai dan memuat paragraf pemilihan penyakit beserta batas interpretasi rekap Ceva.
- Proporsi split final, jumlah sampel, dan sumber langsung setiap citra/anotasi belum ditetapkan dalam uraian karena belum ada protokol final yang dapat diverifikasi. Nilai tersebut perlu diisi dari data aktual sebelum hasil eksperimen dilaporkan.
- `daftar-pustaka-final-v3.bib` tidak diubah.

## Penyusunan tahapan DSRM sebagai daftar

| Bagian | Perubahan | Alasan |
|---|---|---|
| 3.1 Tahapan DSRM | Enam tahap disusun dalam lingkungan `enumerate`; setiap item menampilkan nama tahap dalam Bahasa Indonesia dan nama bahasa Inggris dengan huruf miring, diikuti uraian tahap. | Menampilkan urutan enam tahapan DSRM sebagai daftar bernomor dan menjaga formatnya konsisten. |

## Konfigurasi build Bab 3 lengkap

| Bagian | Perubahan | Alasan |
|---|---|---|
| `file/bab3-lengkap-final.tex` | Menambahkan preamble dan penutup dokumen agar berkas lengkap dapat dikompilasi langsung; nomor bagian dimulai dari Bab 3. | Berkas sebelumnya hanya berupa isi bab dan tidak dapat dibuild secara mandiri. |
| Build LaTeX Workshop | Memakai recipe XeLaTeX tanpa `latexmk`; `file/bab3.tex` diarahkan ke `bab3-lengkap-final.tex` sebagai root. | Menghindari ketergantungan Perl dan menetapkan berkas final sebagai sumber build utama Bab 3. |
| Tabel | Mengubah 13 tabel menjadi `tabularx` selebar `\textwidth`, menyesuaikan proporsi kolom, dan menambahkan titik pemenggalan tak tercetak pada nama kode yang panjang. | Menjaga isi tabel dalam batas area teks A5 tanpa mengecilkan tabel secara keseluruhan. |
| Persamaan | Memecah persamaan gerbang konsistensi dan skor \textit{retrieval} ke beberapa baris dengan `aligned`; menambahkan label pada gambar DSRM yang dirujuk teks. | Mencegah rumus melewati margin dan menghilangkan referensi gambar yang belum terdefinisi. |
| Keluaran Word | Mengonversi sumber dengan Pandoc menjadi `file/bab3-lengkap-final.docx`; mengatur halaman A5, margin 2,5/2 cm, Book Antiqua 10 pt, dan lebar tabel sesuai area teks (5.840 twips). | Memenuhi permintaan keluaran Word dan mempertahankan tata letak halaman naskah. |

XeLaTeX berhasil dikompilasi untuk validasi: tabel dan persamaan tidak lagi menghasilkan peringatan `Overfull \hbox`, dan referensi `fig:dsrm_flow` terselesaikan. Empat peringatan overflow masih berasal dari baris panjang pada contoh JSON di lingkungan `verbatim`, bukan dari tabel atau persamaan.

# Formatting Skill: Laporan Tugas Akhir LaTeX

## Tujuan

Meninjau dan merapikan naskah LaTeX laporan tugas akhir sesuai ketentuan bahasa ilmiah dan tata tulis yang diberikan pengguna, tanpa mengubah isi substantif.

## Ketentuan bahasa

- Gunakan ejaan dan istilah baku Bahasa Indonesia dalam ragam ilmiah.
- Gunakan istilah secara lugas dan konsisten, serta kalimat dengan unsur gramatikal yang lengkap.
- Gunakan imbuhan dan kata tugas secara tepat dan eksplisit.
- Susun paragraf dengan satu ide pokok, ide pendukung, dan keterkaitan antarkalimat.
- Hindari persona seperti “saya”, “kami”, dan “kita”.
- Jangan mengubah klaim, data, angka, sitasi, atau maksud penulis.
- Koreksi bahasa yang mengubah teks harus dicatat dalam `perubahan.md` dengan bagian, teks sebelum, teks sesudah, dan alasan.

## Ketentuan tata tulis

- Kertas A5 (14,8 × 21 cm), untuk pencetakan bolak-balik.
- Huruf Book Antiqua 10 pt.
- Margin kiri 2,5 cm, atas 2,5 cm, kanan 2 cm, dan bawah 2 cm.
- Spasi isi 1,15; kutipan langsung lebih dari empat baris menggunakan spasi tunggal.
- Kertas khusus untuk gambar atau bagan boleh digunakan dan dilipat mengikuti ukuran naskah.

## Aturan pengerjaan

1. Baca seluruh sumber sebelum mengedit; inventarisasi judul, subjudul, tabel, persamaan, sitasi, dan bagian yang tidak konsisten.
2. Pastikan mesin kompilasi LaTeX mendukung Book Antiqua. Bila memakai `fontspec`, gunakan XeLaTeX atau LuaLaTeX; jangan diam-diam mengganti font dengan font lain.
3. Terapkan struktur judul menggunakan perintah sectioning LaTeX secara konsisten. Pertahankan teks judul dan urutan bagian yang dimaksud.
4. Tata tabel dengan lingkungan tabel yang sesuai dan tata rumus dengan lingkungan matematika LaTeX. Jangan mengarang rumus atau mengubah makna simbol; bila sumber rumus rusak atau ambigu, catat dan minta konfirmasi.
5. Pertahankan isi substantif, angka, satuan, rujukan, dan urutan argumen. Perubahan perintah LaTeX untuk tata letak tidak dianggap perubahan isi.
6. Catat seluruh koreksi bahasa di `perubahan.md`, termasuk ejaan yang diperbaiki. Jangan menyunting ulang prosa secara bebas.
7. Bila pengguna meminta karakter teks tetap sama, hitung karakter teks isi secara terpisah dari perintah markup LaTeX. Laporkan dengan jelas setiap perubahan yang dikecualikan, termasuk koreksi bahasa.
8. Setelah mengedit, tinjau diff, pastikan semua perubahan teks tercatat, lalu kompilasi dengan mesin LaTeX yang sesuai bila tersedia. Laporkan jika kompilasi tidak dapat dijalankan atau ada peringatan yang belum terselesaikan.

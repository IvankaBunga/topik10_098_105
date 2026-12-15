
# Panduan Pengumpulan Proyek DSL
## Programming Language Pragmatics (PLP)

Panduan ini berlaku untuk mahasiswa kelas 2C dan 2D dalam mengembangkan dan mengumpulkan proyek Domain-Specific Language (DSL).

## 1. Repository Perkuliahan

Seluruh proyek dikumpulkan melalui repository GitHub:

`programming-language-pragmatics`

Repository ini menyediakan dokumentasi, template, dan folder pengumpulan proyek untuk setiap kelas.

## 2. Pembagian Folder Kelas

Mahasiswa wajib menggunakan folder sesuai kelas masing-masing.

- Kelas 2C: `dsl-projects/kelas-2C/`
- Kelas 2D: `dsl-projects/kelas-2D/`

Jangan mengumpulkan proyek pada folder kelas yang berbeda.

## 3. Mekanisme Pengumpulan

Pengumpulan dilakukan melalui mekanisme Fork dan Pull Request.

### Langkah 1 – Fork Repository

1. Buka repository utama PLP.
2. Klik tombol Fork.
3. Pilih akun GitHub pribadi atau akun perwakilan kelompok.
4. Pertahankan nama repository.
5. Klik Create fork.

### Langkah 2 – Membuat Folder Proyek

Pada repository hasil Fork, buka folder kelas masing-masing.

Buat folder baru dengan nama yang menggambarkan proyek DSL kelompok.

Contoh:

`dsl-projects/kelas-2C/java-naming-validator/`

Nama folder harus menggunakan huruf kecil dan tanda hubung (-).

### Langkah 3 – Mengisi Folder Proyek

Setiap kelompok wajib menyediakan:

- README.md: dokumentasi utama proyek.
- grammar.lark: definisi grammar DSL.
- main.py: implementasi DSL menggunakan Python dan Lark.
- test_cases/: kumpulan kasus pengujian.
- docs/: dokumentasi rancangan dan pengembangan DSL.

Gunakan template yang tersedia pada folder `templates/` sebagai acuan.

### Langkah 4 – Mengembangkan dan Menguji DSL

Setiap kelompok wajib mendokumentasikan:

1. Latar belakang dan tujuan DSL.
2. Praktik atau standar acuan.
3. Rancangan grammar DSL.
4. Rules atau aturan validasi.
5. Implementasi dan semantic analysis.
6. Test cases valid dan tidak valid.
7. Hasil pengujian.

### Langkah 5 – Mengirimkan Pull Request

Setelah proyek selesai:

1. Buka repository hasil Fork.
2. Pilih menu Pull requests.
3. Klik New pull request.
4. Pastikan repository tujuan adalah repository utama dosen.
5. Pastikan perubahan berasal dari repository hasil Fork kelompok.
6. Berikan judul Pull Request dengan format:

   `DSL Kelas [Kode Kelas] - [Nama Proyek]`

7. Tuliskan nama kelompok dan anggota pada deskripsi.
8. Klik Create pull request.

## 4. Ketentuan Pengumpulan

1. Setiap kelompok hanya mengajukan satu Pull Request untuk proyeknya.
2. Folder proyek harus berada pada direktori kelas yang sesuai.
3. Dokumentasi, grammar, rules, implementasi, dan pengujian harus tersedia.
4. Proyek harus dapat dijalankan dan diuji.
5. Setiap anggota kelompok harus dicantumkan dalam README.md.
6. Jika terdapat revisi, kelompok wajib memperbaiki proyek berdasarkan masukan dosen.

## 5. Pemeriksaan oleh Dosen

Dosen akan memeriksa Pull Request yang diajukan.

Status pemeriksaan dapat berupa:

- Accepted: proyek diterima.
- Changes requested: kelompok harus melakukan revisi.
- Closed: pengajuan ditutup.

## 6. Referensi

- Folder template: `templates/`
- Dokumentasi perkuliahan: `docs/`
- Folder pengumpulan: `dsl-projects/`

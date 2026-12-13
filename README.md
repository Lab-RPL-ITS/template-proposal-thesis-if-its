# Template LaTeX Proposal Tesis Departemen Teknik Informatika ITS

[![build status](https://img.shields.io/github/actions/workflow/status/danielcristho/template-proposal-thesis-if-its/ci.yml?branch=main&label=build)](https://github.com/danielcristho/template-proposal-thesis-if-its/actions/workflows/ci.yml)
[![pdf](https://img.shields.io/badge/pdf-lihat%20contoh-blue)](https://danielcristho.github.io/template-proposal-thesis-if-its/proposal-tesis.pdf)
[![last commit](https://img.shields.io/github/last-commit/danielcristho/template-proposal-thesis-if-its)](https://github.com/danielcristho/template-proposal-thesis-if-its/commits/main)
[![repo size](https://img.shields.io/github/repo-size/danielcristho/template-proposal-thesis-if-its)](https://github.com/danielcristho/template-proposal-thesis-if-its)
[![license](https://img.shields.io/github/license/danielcristho/template-proposal-thesis-if-its)](./LICENSE)
[![made with latex](https://img.shields.io/badge/made%20with-LaTeX-008080?logo=latex)](https://www.latex-project.org/)

Repositori ini berisi template [LaTeX](https://www.latex-project.org/) untuk proposal tesis Program Magister (S2) Teknik Informatika [Institut Teknologi Sepuluh Nopember](https://www.its.ac.id/) (ITS). Format mengikuti Pedoman Penyusunan Tesis ITS dan Template Proposal Tesis Departemen Teknik Informatika.

Struktur proyek mengacu pada [Lab-RPL-ITS/template-proposal-ta-if-its](https://github.com/Lab-RPL-ITS/template-proposal-ta-if-its) untuk proposal tugas akhir S1.

> Contoh file PDF dari template ini bisa dilihat di [sini](https://danielcristho.github.io/template-proposal-thesis-if-its/proposal-tesis.pdf). Judul, nama mahasiswa, dan dosen pembimbing pada contoh tersebut fiktif.

## Fitur

### Format dan Struktur Dokumen

- Ukuran halaman A4, margin, dan font Times sesuai Pedoman Penyusunan Tesis ITS
- Penomoran halaman romawi untuk bagian awal dan arab untuk isi
- Sampul proposal tesis dengan latar kuning
- Lembar pengesahan dengan dosen penguji dan calon dosen pembimbing
- Abstrak dalam bahasa Indonesia dan Inggris

### Komponen Proposal

- **Pendahuluan**: Latar belakang, rumusan masalah, tujuan, manfaat, kontribusi, dan batasan masalah
- **Kajian Pustaka**: Dasar teori dan posisi penelitian terhadap penelitian terkait
- **Metodologi Penelitian**: Tahapan penelitian, rancangan evaluasi, dan jadwal penelitian

### Fitur LaTeX Lanjutan

- Sistem referensi Harvard menggunakan BibLaTeX dan Biber, dengan et al. pada kutipan lebih dari dua penulis
- Penomoran gambar, tabel, dan persamaan secara otomatis
- Daftar isi, daftar tabel, dan daftar gambar otomatis
- Diagram dengan TikZ dan algoritma dengan `algorithm2e`
- Tabel jadwal dengan pewarnaan sel
- Identitas proposal di satu file, dipakai ulang di sampul, lembar pengesahan, dan abstrak

### Automasi

- Kompilasi dokumen secara otomatis menggunakan [GitHub Actions](https://github.com/features/actions), lalu PDF diterbitkan ke GitHub Pages

## Cara Menggunakan Template

### 1. File Utama

File utama dokumen adalah [`main.tex`](./main.tex) yang mengatur:

- Package LaTeX yang digunakan
- Konfigurasi format dokumen (margin, font, spasi)
- Struktur dokumen dan urutan bab
- Gaya judul, daftar pustaka, dan penomoran

### 2. Struktur Direktori dan File

#### 📄 [`identitas.tex`](./identitas.tex) - Identitas Proposal

Judul (Indonesia dan Inggris), nama, NRP, dosen pembimbing beserta NIP, bidang keahlian, dan tahun.

#### 📁 [`konten/`](./konten) - Isi Proposal

- `1-pendahuluan.tex` - Latar belakang, rumusan masalah, tujuan, manfaat, kontribusi, batasan masalah
- `2-kajian-pustaka.tex` - Dasar teori dan posisi penelitian
- `3-metodologi.tex` - Tahapan penelitian, rancangan evaluasi, dan jadwal penelitian

#### 📁 [`lainnya/`](./lainnya) - Komponen Tambahan

- `lembar-pengesahan.tex` - Lembar pengesahan proposal tesis
- `abstrak.tex` - Abstrak dalam bahasa Indonesia
- `abstract.tex` - Abstrak dalam bahasa Inggris

#### 📁 [`sampul/`](./sampul) - Halaman Sampul

- `sampul.tex` - Layout sampul
- `latar-sampul.png` - Latar kuning dan logo ITS

#### 📁 [`pustaka/`](./pustaka) - Referensi

- `pustaka.bib` - Database referensi dalam format BibTeX

#### 📁 [`gambar/`](./gambar) - Aset Visual

Tempat menyimpan gambar dan diagram dalam format `.pdf`, `.png`, atau `.jpg`.

### 3. Langkah Penggunaan

1. **Personalisasi Data**: Edit `identitas.tex`
2. **Isi Konten**: Lengkapi setiap file di direktori `konten/` sesuai penelitian Anda
3. **Tambah Referensi**: Masukkan referensi ke `pustaka/pustaka.bib` dalam format BibTeX
4. **Tambah Gambar**: Simpan gambar di direktori `gambar/` dan referensikan di konten
5. **Kompilasi**: Jalankan `latexmk` untuk menghasilkan `main.pdf`

### 4. Tips Penggunaan

- Gunakan label dan reference untuk cross-referencing otomatis
- Gunakan `\parencite{}` untuk sitasi dalam kurung dan `\textcite{}` untuk sitasi dalam kalimat
- Gunakan environment `figure`, `table`, dan `equation` untuk elemen yang perlu dinomori
- Tulis istilah asing dengan `\textit{}`

## Persyaratan Sistem

### LaTeX Distribution

Template ini memerlukan distribusi LaTeX yang lengkap seperti:

- **TeX Live** (Linux/Windows/macOS) - Rekomendasi
- **MiKTeX** (Windows)
- **MacTeX** (macOS)

Template juga dapat dikompilasi di [Overleaf](https://www.overleaf.com/) dengan mengunggah seluruh isi repositori.

### Package Dependencies

- `geometry` - pengaturan margin dan ukuran halaman
- `setspace` - pengaturan spasi baris
- `newtxtext`, `newtxmath` - font Times
- `biblatex` - manajemen referensi dengan Biber
- `graphicx`, `eso-pic` - gambar dan latar sampul
- `tikz` - diagram
- `hyperref` - hyperlink dan bookmark PDF
- `algorithm2e` - formatting algoritma
- `tocloft` - custom table of contents
- `titlesec` - custom section formatting

### Kompilasi

```bash
latexmk -pdf main.tex
```

Atau secara manual:

```bash
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

## Kontribusi

Kontribusi untuk pengembangan template ini sangat diterima. Silakan:

1. Fork repositori ini
2. Buat branch untuk fitur baru (`git checkout -b feature/nama-fitur`)
3. Commit perubahan (`git commit -am 'Menambah fitur baru'`)
4. Push ke branch (`git push origin feature/nama-fitur`)
5. Buat pull request

## Lisensi

Template ini dilisensikan di bawah [Lisensi MIT](./LICENSE). Anda bebas menggunakan, memodifikasi, dan mendistribusikan template ini untuk keperluan akademik maupun komersial.

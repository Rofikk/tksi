# TKSI Ecosystem Architecture
Versi 1.0 | 8 Desember 2026

## 1. Gambaran
Ekosistem TKSI terdiri dari empat lapisan yang saling berhubungan tetapi memiliki fungsi berbeda.

## 2. Lapisan
### A. Knowledge governance
Master Context, Blueprint, domain register, standar, template, roadmap, dan catatan perubahan. Lapisan ini menjaga arah dan konsistensi.

### B. Knowledge portal
Website statis GitHub Pages sebagai antarmuka publik. Komponen saat ini mencakup beranda, panduan, register pengetahuan, materi KO, JUTPI, glosarium, referensi, partisipasi, tentang, dan informasi Instagram.

### C. Applied tools
Kawan Bus Petugas merupakan aplikasi pendukung yang memiliki dokumentasi arsitektur tersendiri. Aplikasi ini tidak otomatis menjadi sumber kebijakan atau representasi resmi operator. Detail operasional dan data pengguna harus mengikuti dokumentasi, izin, dan tata kelola yang relevan.

### D. Distribution and engagement
Instagram `@tksi.mobility` dan kanal sosial lain menyebarkan ringkasan pengetahuan dan mengarahkan audiens ke portal. Kanal distribusi tidak menggantikan artikel sumber atau dokumen referensi.

## 3. Alur pengetahuan
Sumber dan data → seleksi dan verifikasi → Knowledge Object → review → publikasi portal → ringkasan distribusi → umpan balik → evaluasi dan revisi.

Umpan balik masyarakat merupakan masukan yang perlu diverifikasi; bukan bukti tunggal untuk menyimpulkan kondisi sistem atau kinerja operator.

## 4. Batas kepercayaan dan tanggung jawab
- Pisahkan fakta terverifikasi, interpretasi, opini, dan usulan.
- Jangan mempublikasikan data pribadi, informasi internal terbatas, atau data operasional sensitif tanpa dasar dan otorisasi.
- Jangan memberi kesan bahwa TKSI mewakili operator atau pemerintah.
- Informasi perjalanan real-time, keadaan darurat, dan pengaduan diarahkan ke kanal resmi yang berwenang.
- Aplikasi pendukung harus memiliki batas akses dan tujuan penggunaan yang jelas.

## 5. Integrasi teknis
Integrasi antarbagian dapat dilakukan melalui tautan stabil, ID KO, metadata, dan dokumentasi API bila kelak diperlukan. Hindari duplikasi definisi dan referensi. Setiap integrasi baru harus mendokumentasikan pemilik data, sumber, tujuan, hak akses, retensi, dan mekanisme pembaruan.

## 6. Komponen repository
- Root: halaman portal dan file konfigurasi publikasi.
- `knowledge/`: materi Knowledge Object.
- `assets/`: stylesheet, JavaScript, dan media.
- `docs/`: dokumentasi proyek dan aplikasi.
- `kawan-bus/`: aplikasi pendukung.
  
Struktur ini mengikuti baseline repository; perubahan struktur harus menjaga tautan relatif dan publikasi GitHub Pages.

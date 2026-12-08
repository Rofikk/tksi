# TKSI Master Context
**Transport Knowledge System Indonesia**  
Dokumen induk konteks proyek | Versi 1.0 | 8 Desember 2026

## 1. Tujuan dokumen
Dokumen ini menjadi sumber konteks kerja bersama untuk pengembangan TKSI. Dokumen menghubungkan arah proyek, arsitektur pengetahuan, standar editorial, website, aplikasi, dan distribusi publikasi. Jika ada perbedaan antara catatan percakapan lama dan source code aktif, kondisi repository yang terverifikasi menjadi baseline teknis; keputusan strategis baru harus dicatat melalui perubahan dokumen ini.

## 2. Identitas dan posisi
TKSI adalah inisiatif pengetahuan independen yang menghubungkan teori, kebijakan, perencanaan, operasi, dan pengalaman pelanggan dalam transportasi Indonesia. TKSI bertujuan membantu pembaca memahami perjalanan, membaca hubungan antarbagian sistem, serta mengubah pengalaman menjadi pengamatan dan usulan perbaikan yang faktual.

TKSI bukan kanal resmi PT Transportasi Jakarta atau operator/pemerintah mana pun. TKSI tidak menggantikan informasi perjalanan terkini, layanan darurat, kanal laporan, maupun kanal pengaduan resmi.

## 3. Prinsip kerja
1. Evidence-based: klaim faktual dan teknis ditopang sumber yang dapat ditelusuri.
2. Reader-first: materi dimulai dari pertanyaan dan kebutuhan pembaca, lalu memperkenalkan istilah teknis.
3. Traceable: setiap materi memiliki identitas, versi, status, dan referensi.
4. Consistent: istilah, sitasi, struktur, dan metadata digunakan secara konsisten.
5. Independent: batas hubungan TKSI dengan organisasi/operator dijelaskan secara terbuka.
6. Iterative: materi dan aplikasi diperbaiki melalui review, umpan balik, dan pembaruan terkontrol.
7. Accessible: halaman dapat digunakan melalui perangkat dan kebutuhan akses yang beragam.

## 4. Snapshot repository
Baseline yang diperiksa pada 8 Desember 2026:
- Repository: `Rofikk/tksi`, public.
- Default branch: `main`.
- Implementasi website: HTML, CSS, dan JavaScript statis untuk GitHub Pages.
- Halaman utama yang teridentifikasi: `index.html`, `panduan.html`, `domain.html`, `perbaikan.html`, `tentang.html`, `jutpi.html`, `glosarium.html`, `referensi.html`, dan `instagram.html`.
- Materi KO-001: `knowledge/transportasi.html`.
- Aplikasi pendukung: `kawan-bus/`.
- Aset: `assets/css`, `assets/img`, dan `assets/js`.
- Dokumentasi aplikasi Kawan Bus sudah ada di `docs/`.

Website yang dirujuk source saat audit: https://rofikk.github.io/tksi/

## 5. Arsitektur pengetahuan saat ini
Register pada `domain.html` menampilkan tujuh domain dan rentang 140 Knowledge Object:
- D01 Foundation of Transportation (KO-001–KO-020)
- D02 Transportation Planning (KO-021–KO-040)
- D03 Public Transport (KO-041–KO-060)
- D04 Operation Management (KO-061–KO-080)
- D05 Intelligent Transportation Systems (KO-081–KO-100)
- D06 Transportasi Indonesia (KO-101–KO-120)
- D07 Smart Operation (KO-121–KO-140)

Register bukan bukti bahwa seluruh KO telah ditulis atau diterbitkan. Pada snapshot audit, halaman Pengetahuan menyatakan satu KO diterbitkan; KO-001 merupakan materi aktif yang ditautkan. Status mutu dan status publikasi harus dibaca terpisah: materi yang tersedia di website belum otomatis berarti telah lolos validasi ahli.

## 6. Materi dan kanal
- KO-001 Transportasi: materi fondasi dengan 19 bagian yang ditautkan ke referensi.
- JUTPI: materi kontekstual mengenai Jabodetabek sebagai satu sistem metropolitan, dengan rujukan laporan JICA dan Perpres terkait.
- Glosarium: istilah yang diselaraskan dengan materi dan sumber.
- Referensi: bibliografi dan panduan sitasi APA 7 dengan penyesuaian untuk regulasi Indonesia.
- Instagram `@tksi.mobility`: kanal distribusi dan pengantar menuju materi portal, bukan sumber otoritatif pengganti artikel/referensi.
- Kawan Bus Petugas: aplikasi/penerapan pendukung yang didokumentasikan terpisah dari portal publik.

Angka historis seperti jumlah istilah atau referensi harus diverifikasi ulang dari source terbaru sebelum digunakan sebagai statistik resmi.

## 7. Model pengelolaan
Setiap Knowledge Object minimal memiliki: ID, judul, domain, tujuan pembelajaran, audiens/prasyarat, isi, istilah, visual/tabel/rumus bila relevan, studi kasus bila relevan, referensi, relasi ke KO lain, pemilik/penanggung jawab, versi, tanggal perubahan, status review, dan status publikasi.

Status yang direkomendasikan:
- Planned: terdaftar dalam arsitektur, belum menjadi draft.
- Draft: materi sedang disusun.
- In Review: menunggu pemeriksaan.
- Verified: pemeriksaan substansi dan referensi selesai sesuai kriteria.
- Published: dipublikasikan setelah gerbang mutu terpenuhi.
- Needs Update: perlu diperbarui.
- Archived: tidak lagi menjadi materi aktif.

## 8. Hubungan dengan source code
Dokumentasi ini menjelaskan maksud dan aturan. Source code adalah implementasi aktual. Perubahan arsitektur atau kebijakan konten harus memperbarui dokumen terkait dan implementasi yang terdampak. Jangan mengubah URL, canonical, sitemap, navigasi, atau identitas repository sebagai efek samping dari pekerjaan dokumentasi tanpa keputusan migrasi tersendiri.

## 9. Tata kelola perubahan
- Perubahan dilakukan pada branch pengembangan, bukan langsung pada `main`.
- Setiap perubahan dikelompokkan dalam commit dengan pesan yang menjelaskan maksud.
- Pull Request menjelaskan ruang lingkup, alasan, file terdampak, pemeriksaan, risiko, dan tindak lanjut.
- Merge dilakukan setelah pemeriksaan dan persetujuan pemilik repository.
- Dokumen ini ditinjau saat ada perubahan besar pada visi, struktur domain, standar, status produk, atau batas independensi.

## 10. Keputusan yang belum dianggap final
- Migrasi identitas repository/domain ke nama `tksi` atau `tksi-nbrt` belum dianggap terlaksana.
- Penambahan domain atau perubahan rentang KO memerlukan keputusan arsitektur dan pembaruan register.
- Status verifikasi ilmiah KO-001 perlu dibuktikan melalui catatan review, bukan disimpulkan dari keberadaan halaman.
- Detail operasional Kawan Bus tetap mengikuti dokumentasi aplikasi dan tidak otomatis menjadi kebijakan umum TKSI.

## 11. Dokumen terkait
- [Master Blueprint](TKSI-MASTER-BLUEPRINT.md)
- [Development Roadmap](TKSI-DEVELOPMENT-ROADMAP.md)
- [Ecosystem Architecture](architecture/TKSI-ECOSYSTEM.md)
- [TKSI Standards](standards/)

# TKSI Master Context
**Transport Knowledge System Indonesia**  
**Knowledge for Better Mobility**  
Dokumen induk konteks proyek | Versi 1.1 | 8 Desember 2026

## 1. Tujuan dokumen
Dokumen ini menjadi sumber konteks kerja bersama untuk pengembangan TKSI. Dokumen menghubungkan visi, arsitektur pengetahuan, standar, website, aplikasi, dan distribusi publikasi. Master Context menjaga kesinambungan keputusan lintas sesi dan lintas perubahan repository. Source code aktif menjadi baseline teknis; Master Context menjadi rujukan arah dan kerangka kerja. Bila keduanya berbeda, perbedaannya harus dicatat dan diselesaikan secara eksplisit, bukan diseragamkan diam-diam.

## 2. Identitas, visi, dan posisi
TKSI (Transport Knowledge System Indonesia) adalah basis pengetahuan transportasi perkotaan Indonesia yang ilmiah, dapat ditelusuri, dan dapat dipelihara. TKSI menghubungkan ilmu, kebijakan, perencanaan, teknologi, operasi, dan pengalaman perjalanan.

**Visi:** membangun basis pengetahuan transportasi perkotaan Indonesia yang ilmiah, traceable, dan maintainable.  
**Motto:** *Knowledge for Better Mobility.*

TKSI merupakan inisiatif independen. TKSI bukan kanal resmi PT Transportasi Jakarta atau operator/pemerintah mana pun, tidak mewakili pernyataan organisasi tersebut, dan tidak menggantikan informasi perjalanan terkini, layanan darurat, kanal laporan, maupun kanal pengaduan resmi.

## 3. Prinsip kerja
1. **Scientific and evidence-based:** materi disusun melalui kajian literatur, pemeriksaan konsep, dan bukti yang relevan.
2. **Traceable:** klaim, definisi, data, dan keputusan editorial dapat ditelusuri ke sumber.
3. **Consistent:** istilah, struktur domain, metadata, sitasi, diagram, tabel, dan rumus mengikuti standar.
4. **Maintainable:** materi memiliki identitas, versi, pemilik, status, dan riwayat perubahan.
5. **Reviewed and verified:** materi melewati pemeriksaan yang sesuai sebelum diberi status Verified.
6. **Indonesia-contextualized:** teori dan praktik global dikaji bersama konteks kebijakan, data, dan praktik Indonesia.
7. **Reader-first:** pembaca diperkenalkan melalui masalah/konteks dan pertanyaan yang relevan sebelum dibawa ke istilah teknis.
8. **Independent and responsible:** batas independensi, privasi, dan tanggung jawab publik dijaga.

## 4. Snapshot repository
Baseline yang diperiksa pada 8 Desember 2026:
- Repository: `Rofikk/tksi`, public; default branch `main`.
- Implementasi portal: HTML, CSS, dan JavaScript statis untuk GitHub Pages.
- Halaman yang teridentifikasi: `index.html`, `panduan.html`, `domain.html`, `perbaikan.html`, `tentang.html`, `jutpi.html`, `glosarium.html`, `referensi.html`, dan `instagram.html`.
- Materi KO-001: `knowledge/transportasi.html`.
- Aplikasi pendukung: `kawan-bus/`.
- Aset: `assets/css`, `assets/img`, dan `assets/js`.
- Dokumentasi Kawan Bus sudah ada di `docs/`.

Alamat yang dirujuk source saat audit: https://rofikk.github.io/tksi/

## 5. Arsitektur domain: blueprint dan register publik
Master Context historis mencatat blueprint awal dengan **10 domain**. Dalam perkembangan portal, register publik pada `domain.html` menampilkan **7 domain** dan 140 slot KO. Kedua tahap ini adalah bagian dari evolusi arsitektur, bukan dua daftar yang boleh dicampur atau dianggap identik.

Register publik yang terverifikasi pada source saat audit:
- D01 Foundation of Transportation (KO-001–KO-020)
- D02 Transportation Planning (KO-021–KO-040)
- D03 Public Transport (KO-041–KO-060)
- D04 Operation Management (KO-061–KO-080)
- D05 Intelligent Transportation Systems (KO-081–KO-100)
- D06 Transportasi Indonesia (KO-101–KO-120)
- D07 Smart Operation (KO-121–KO-140)

Nama domain dan rentang di atas mengikuti `domain.html`. Detail nama dan cakupan tiga domain tambahan pada blueprint historis 10-domain harus dirujuk ke Master Context/blueprint historis asli sebelum direkonstruksi; dokumen ini tidak mengarang nama domain yang belum terverifikasi. Register 140 slot tidak berarti 140 materi telah ditulis atau diterbitkan.

## 6. Materi dan kanal saat ini
- **KO-001 Transportasi:** materi fondasi pada `knowledge/transportasi.html`; struktur pembaca dimulai dari konteks/cerita, lalu urgensi, tujuan belajar, peta konsep, definisi, perbandingan definisi, sintesis TKSI, dan evolusi konsep.
- **JUTPI:** materi kontekstual mengenai Jabodetabek sebagai satu sistem metropolitan.
- **Glosarium:** istilah yang diselaraskan dengan materi dan sumber.
- **Referensi:** bibliografi dan panduan sitasi, menggunakan APA 7 sebagai basis dengan penyesuaian dokumen resmi Indonesia.
- **Instagram `@tksi.mobility`:** kanal distribusi dan pengantar ke portal, bukan pengganti artikel atau referensi.
- **Kawan Bus Petugas:** aplikasi pendukung yang didokumentasikan terpisah dari portal pengetahuan publik.

Angka jumlah istilah, referensi, dan konten harus diverifikasi dari source terbaru sebelum diklaim sebagai statistik aktif.

## 7. Standar TKSI
Delapan standar yang ditetapkan dalam kerangka TKSI:
1. TKSI-001 — Definitions / Cara Menulis Definisi.
2. TKSI-002 — Diagrams.
3. TKSI-003 — Tables.
4. TKSI-004 — Formulas.
5. TKSI-005 — Case Studies.
6. TKSI-006 — References.
7. TKSI-007 — Review.
8. TKSI-008 — Publication.

Dokumen standar pada folder `docs/standards/` merupakan kodifikasi awal untuk ditinjau terhadap naskah Master Context/standar historis lengkap. Jangan menganggap rincian tambahan yang belum tercatat di sumber historis sebagai keputusan lama yang telah disahkan.

## 8. Metadata dan siklus Knowledge Object
Metadata KO yang pernah ditetapkan mencakup:
- ID/kode, judul, domain, owner/penanggung jawab.
- Versi, revisi/tanggal pembaruan, dan status.
- Ringkasan, tujuan belajar, prasyarat, estimasi waktu baca, dan kata kunci.
- Tingkat/kualitas referensi dan jumlah referensi.
- Diagram, rumus, dan studi kasus yang relevan.
- KO terkait/relasi pengetahuan.

Alur kerja pengembangan KO mencakup kajian literatur, review terminologi, perbandingan sumber/kerangka internasional dan Indonesia, sintesis TKSI, diagram, studi kasus, relasi pengetahuan, serta agenda pengembangan atau riset lanjutan. Pemeriksaan mutu meliputi substansi/teknis, referensi, diagram, penulisan, konteks Indonesia, relasi pengetahuan, konsistensi editorial, APA, dan proofreading.

Siklus historis yang digunakan: **Draft → Review → Verified → Published → Updated → Archived**. Status Published tidak otomatis membuktikan bahwa materi Verified; catatan review harus tersedia.

## 9. Hubungan dengan source code
Dokumentasi menjelaskan maksud, aturan, dan keputusan; source code adalah implementasi aktual. Jangan mengubah URL, canonical, sitemap, navigasi, atau identitas repository sebagai efek samping pekerjaan dokumentasi tanpa keputusan migrasi tersendiri. Setiap perubahan arsitektur atau kebijakan konten harus menilai dampaknya terhadap halaman portal dan aplikasi terkait.

## 10. Tata kelola perubahan
- Kerjakan perubahan pada branch pengembangan, bukan langsung pada `main`.
- Kelompokkan perubahan dalam commit dengan pesan yang jelas.
- Pull Request menjelaskan ruang lingkup, alasan, file terdampak, pemeriksaan, risiko, dan tindak lanjut.
- Merge dilakukan setelah pemeriksaan dan persetujuan pemilik repository.
- Perubahan visi, domain, standar, template KO, atau siklus publikasi harus dicatat sebagai keputusan arsitektur.

## 11. Hal yang belum dianggap final
- Migrasi identitas repository/domain ke nama `tksi` atau `tksi-nbrt` belum dianggap terlaksana.
- Rekonstruksi daftar lengkap 10 domain historis memerlukan sumber Master Context/blueprint asli.
- Status validasi ilmiah KO-001 harus dibuktikan melalui catatan review, bukan disimpulkan dari keberadaan halaman.
- Rincian standar yang dikodifikasi pada branch ini memerlukan pencocokan akhir dengan naskah standar historis.
- Detail operasional Kawan Bus tetap mengikuti dokumentasi aplikasi dan tidak otomatis menjadi kebijakan umum TKSI.

## 12. Dokumen terkait
- [Master Blueprint](TKSI-MASTER-BLUEPRINT.md)
- [Development Roadmap](TKSI-DEVELOPMENT-ROADMAP.md)
- [Ecosystem Architecture](architecture/TKSI-ECOSYSTEM.md)
- [TKSI Standards](standards/)

# LAPORAN PRAKTIKUM ADBO
## PERTEMUAN 7: SEQUENCE DIAGRAM

- **Nama:** Syakila Nurul Ijati
- **NIM:** 2406060
- **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (ADBO)
- **Program Studi:** S1 Teknik Informatika (Semester 5)

---

### A. TUJUAN PRAKTIKUM

Praktikum pada Pertemuan 7 dilaksanakan dengan tujuan agar mahasiswa dapat:

1. Menerjemahkan skenario use case menjadi rangkaian interaksi antara aktor dengan objek yang terdapat pada sistem.
2. Mengidentifikasi aktor, lifeline, pesan, serta respons yang dibutuhkan dalam sebuah interaksi.
3. Memodelkan percabangan dan proses yang bersifat opsional menggunakan combined fragment yang tepat.
4. Memastikan susunan pesan dan kondisi pada setiap alur tetap sesuai dengan skenario yang menjadi acuan.
5. Melakukan pengecekan terhadap konsistensi diagram sebelum menyimpan file Draw.io dan melakukan ekspor ke format PNG.

### B. DASAR TEORI

1. **Sequence Diagram**

   Sequence diagram adalah salah satu diagram interaksi pada UML yang digunakan untuk menunjukkan komunikasi atau pertukaran pesan antara aktor dan objek berdasarkan urutan waktu. Alur interaksi dibaca dari bagian atas menuju bagian bawah pada masing-masing lifeline.

2. **Unsur Sequence Diagram**

   - **Aktor:** entitas dari luar sistem yang melakukan interaksi dengan sistem.
   - **Lifeline:** representasi aktor maupun objek yang berperan dalam suatu interaksi.
   - **Pesan:** komunikasi berupa permintaan maupun respons yang dikirimkan dari satu lifeline ke lifeline lainnya.
   - **Activation:** bagian pada lifeline yang menunjukkan periode ketika suatu proses sedang dijalankan.
   - **Combined fragment:** bagian yang digunakan untuk mengelompokkan alur tertentu, seperti kondisi, percabangan, maupun pengulangan.

3. **Combined Fragment**

   - `alt` digunakan untuk menunjukkan beberapa kemungkinan alur berdasarkan kondisi atau guard. Dari beberapa operand yang tersedia, hanya satu alur yang dijalankan sesuai kondisi.
   - `opt` digunakan untuk menggambarkan proses tambahan yang hanya dilakukan apabila kondisi tertentu terpenuhi.
   - `ref` digunakan untuk mengacu pada interaksi atau use case lain yang penjelasannya terdapat pada diagram terpisah.

### C. HASIL PRAKTIKUM

Sequence diagram dibuat berdasarkan skenario P05 dan kemudian disesuaikan dengan activity diagram P06. Artefak P07 yang berhasil dibuat adalah sebagai berikut:

| Sistem | Use case | Aktor | Berkas hasil |
|---|---|---|---|
| LAB | LAB-UC03 – Ajukan Peminjaman | Peminjam | [Draw.io](../04_model_analisis/P07/LAB/P07_2406044_LAB_sequence_peminjaman_v01.drawio) · [PNG](../04_model_analisis/P07/LAB/P07_2406044_LAB_sequence_peminjaman_v01.png) |
| LAB | LAB-UC11 – Catat Pengembalian Peralatan | Petugas Laboratorium | [Draw.io](../04_model_analisis/P07/LAB/P07_2406044_LAB_sequence_pengembalian_v01.drawio) · [PNG](../04_model_analisis/P07/LAB/P07_2406044_LAB_sequence_pengembalian_v01.png) |
| LAB | LAB-UC06 – Proses Keputusan Peminjaman | Petugas Laboratorium | [Draw.io](../04_model_analisis/P07/LAB/P07_2406044_LAB_sequence_keputusan_v01.drawio) · [PNG](../04_model_analisis/P07/LAB/P07_2406044_LAB_sequence_keputusan_v01.png) |
| SIA | SIA-UC07 – Lihat Kalender Akademik; SIA-UC08 – Input Nilai Mata Kuliah; SIA-UC09 – Lihat KHS | Civitas Akademika; Dosen; Mahasiswa | [Draw.io](../04_model_analisis/P07/SIA/P07_2406044_SIA_sequence_v01.drawio) · [PNG](../04_model_analisis/P07/SIA/P07_2406044_SIA_sequence_v01.png) |

Pada sistem LAB, sequence diagram menggambarkan beberapa kemungkinan alur yang berkaitan dengan pengajuan peminjaman, proses pengembalian, dan pengambilan keputusan peminjaman. Sementara itu, diagram SIA menggabungkan tiga sequence diagram dalam satu kanvas. Diagram tersebut juga mencakup kondisi alternatif, seperti kalender akademik yang belum tersedia, nilai yang tidak valid atau mata kuliah yang bukan diampu oleh dosen, serta kondisi ketika nilai KHS belum dipublikasikan.

### D. ANALISIS

Pembuatan sequence diagram membantu memberikan gambaran yang lebih jelas mengenai objek yang terlibat serta urutan pesan yang diperlukan untuk menjalankan suatu skenario use case. Pada sistem LAB, fragment `ref` digunakan untuk merepresentasikan interaksi **Periksa Ketersediaan** dan **Periksa Kondisi Peralatan**. Sementara itu, penggunaan `alt` dan `opt` digunakan untuk menunjukkan alur alternatif serta proses pencetakan bukti yang sifatnya tidak wajib.

Pada sistem SIA, penggunaan guard digunakan untuk membedakan alur utama dengan kondisi alternatif berdasarkan skenario yang telah dibuat sebelumnya.

Penamaan lifeline serta operasi pada sequence diagram SIA masih berada pada tahap draft dan diturunkan dari artefak P05 dan P06. Oleh karena itu, bagian tersebut masih perlu dilakukan pengecekan kembali dengan diagram kelas kandidat maupun arahan dari dosen agar konsistensinya dapat dipastikan.

### E. KESIMPULAN

Praktikum P07 menghasilkan sequence diagram untuk tiga use case pada sistem LAB dan tiga use case pada sistem SIA. Diagram yang dibuat menunjukkan hubungan serta urutan interaksi antara aktor dan objek dalam menjalankan skenario use case. Selain itu, combined fragment digunakan untuk menggambarkan alur alternatif, proses opsional, dan referensi terhadap interaksi lainnya.

Seluruh artefak hasil praktikum disimpan dalam format Draw.io dan PNG sehingga file dapat digunakan kembali untuk proses pengeditan maupun pemeriksaan terhadap hasil diagram.

### F. REFERENSI

1. Object Management Group. (2017). *OMG Unified Modeling Language (OMG UML), Version 2.5.1*.
2. Institut Teknologi Garut. (2026). *Praktikum Pertemuan 8* [PDF], materi Sequence Diagram.
3. Institut Teknologi Garut. (2026). *Skenario Use Case P05 LAB dan SIA*.
4. Institut Teknologi Garut. (2026). *Activity Diagram P06 LAB dan SIA*.
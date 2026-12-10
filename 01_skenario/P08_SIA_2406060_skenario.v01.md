# Skenario P08 SIA

## Tujuan dan sumber

Berkas ini merangkum skenario SIA yang menjadi dasar perancangan class diagram desain P08. Isinya diturunkan dari skenario P05 SIA serta sequence diagram P07 dan tidak menambahkan use case, kebutuhan, aktor, status, atau aturan bisnis baru.

Sumber skenario terperinci:

- [Skenario P05 SIA](../04_model_analisis/P05/SIA/P05_2406060_SIA_usecase_v01.drawio)
- [Activity diagram P06 SIA](../04_model_analisis/P06/SIA/P06_2406060_SIA_activity_v01.drawio)
- [Sequence diagram P07 SIA](../04_model_analisis/P07/SIA/)

Use case yang dirujuk pada P08:

| ID | Use case | Aktor |
|---|---|---|
| SIA-UC01 | Kelola Data Mahasiswa | Bagian Akademik |
| SIA-UC04 | Input Nilai Mata Kuliah | Dosen |
| SIA-UC05 | Publikasikan Nilai Mata Kuliah | Bagian Akademik / Dosen |
| SIA-UC06 | Lihat / Cetak KHS | Mahasiswa |

## SIA-UC01 Kelola Data Mahasiswa

**Tujuan:** Data induk mahasiswa (`nim`, `nama`, `prodi`) tercatat, diperbarui, atau dihapus pada sistem.

**Alur normal**

| Langkah | Kegiatan aktor | Respon sistem |
|---|---|---|
| 1 | Bagian Akademik membuka menu pengelolaan data mahasiswa. | |
| 2 | | Sistem menampilkan daftar data mahasiswa yang tersimpan. |
| 3 | Bagian Akademik memilih aksi (tambah, ubah, atau hapus) dan mengisi data `nim`, `nama`, serta `prodi`. | |
| 4 | | Sistem memvalidasi kelengkapan dan keunikan `nim`. |
| 5 | Bagian Akademik mengonfirmasi penyimpanan data. | |
| 6 | | Sistem menyimpan perubahan data mahasiswa melalui `tambah()`, `ubah()`, atau `hapus()` dan menampilkan pesan konfirmasi. |

**Alur alternatif**

| Langkah | Kondisi/kegiatan | Respon sistem |
|---|---|---|
| 7–8 | Data `nim` sudah terdaftar saat penambahan atau isian belum lengkap (cabang langkah 4). | Sistem menampilkan pesan kesalahan dan meminta Bagian Akademik memperbaiki isian. |
| 9–10 | Data mahasiswa yang akan dihapus masih memiliki relasi nilai aktif (cabang langkah 3). | Sistem menolak penghapusan dan menampilkan pesan bahwa data mahasiswa tidak dapat dihapus. |

**Akhir:** Data induk mahasiswa berhasil ditambahkan, diubah, atau dihapus sesuai aksi yang dipilih. Jika validasi gagal, perubahan tidak tersimpan.

## SIA-UC04 Input Nilai Mata Kuliah

**Tujuan:** Nilai mata kuliah mahasiswa tercatat dengan status awal **Belum Terpublikasi**.

**Alur normal**

| Langkah | Kegiatan aktor | Respon sistem |
|---|---|---|
| 1 | Dosen memilih mata kuliah dan daftar mahasiswa peserta kelas. | |
| 2 | | Sistem menampilkan daftar mahasiswa (`nim`, `nama`) beserta kolom isian nilai. |
| 3 | Dosen memasukkan angka `nilai` untuk mahasiswa terkait. | |
| 4 | | Sistem memeriksa rentang `nilai` yang diinput (misalnya 0–100) melalui `inputNilai(nilai: int)`. |
| 5 | Dosen menyimpan data nilai. | |
| 6 | | Sistem menyimpan data nilai mahasiswa dengan `statusPublikasi` awal **Belum Terpublikasi** dan menampilkan konfirmasi. |

**Alur alternatif**

| Langkah | Kondisi/kegiatan | Respon sistem |
|---|---|---|
| 7–8 | Angka `nilai` berada di luar rentang yang diizinkan (cabang langkah 4). | Sistem menolak penyimpanan nilai, menampilkan pesan peringatan rentang nilai tidak valid, dan meminta Dosen memperbaiki input. |

**Akhir:** Nilai mata kuliah mahasiswa tersimpan dengan status **Belum Terpublikasi**. Jika rentang nilai tidak valid, nilai tidak disimpan.

## SIA-UC05 Publikasikan Nilai Mata Kuliah

**Tujuan:** Nilai mata kuliah yang telah diinput diubah statusnya menjadi **Terpublikasi** agar dapat diakses oleh mahasiswa.

**Prasyarat:** Data nilai mata kuliah telah tersimpan dengan status **Belum Terpublikasi**.

**Alur normal**

| Langkah | Kegiatan aktor | Respon sistem |
|---|---|---|
| 1 | Aktor membuka daftar nilai mata kuliah yang berstatus **Belum Terpublikasi**. | |
| 2 | | Sistem menampilkan daftar nilai mahasiswa beserta status publikasinya. |
| 3 | Aktor memilih data nilai yang akan dipublikasikan dan menekan tombol publikasi. | |
| 4 | | Sistem memproses perubahan status melalui `publikasikan()`, mengubah `statusPublikasi` menjadi **Terpublikasi**, dan menampilkan konfirmasi. |

**Alur alternatif**

| Langkah | Kondisi/kegiatan | Respon sistem |
|---|---|---|
| 5–6 | Data nilai masih kosong atau berstatus sudah **Terpublikasi** (cabang langkah 2). | Sistem menonaktifkan opsi publikasi atau menampilkan pesan bahwa nilai belum tersedia / sudah dipublikasikan. |

**Akhir:** Nilai mata kuliah berstatus **Terpublikasi** dan siap dibaca sebagai komponen KHS mahasiswa.

## SIA-UC06 Lihat / Cetak KHS

**Tujuan:** Mahasiswa dapat melihat atau mencetak Kartu Hasil Studi (KHS) berdasarkan nilai yang telah dipublikasikan.

**Alur normal**

| Langkah | Kegiatan aktor | Respon sistem |
|---|---|---|
| 1 | Mahasiswa membuka menu Kartu Hasil Studi (KHS). | |
| 2 | | Sistem membaca data identitas dari `Mahasiswa` (`nim`, `nama`, `prodi`) dan daftar `Nilai Mata Kuliah` milik mahasiswa tersebut yang berstatus **Terpublikasi**. |
| 3 | | Sistem menyusun dan menampilkan dokumen keluaran KHS di layar. |
| 4 | Mahasiswa memilih opsi cetak KHS (opsional). | |
| 5 | | Sistem menghasilkan tampilan/berkas cetak KHS. |

**Alur alternatif**

| Langkah | Kondisi/kegiatan | Respon sistem |
|---|---|---|
| 6–7 | Belum ada nilai mata kuliah yang berstatus **Terpublikasi** (cabang langkah 2). | Sistem menampilkan informasi bahwa nilai belum dipublikasikan sehingga KHS belum dapat ditampilkan secara lengkap. |

**Akhir:** Dokumen keluaran KHS berhasil dibaca dan ditampilkan berdasarkan data `Mahasiswa` dan `Nilai Mata Kuliah` yang berstatus **Terpublikasi** (tanpa membuat entitas penyimpanan KHS terpisah).

## Artefak P08 terkait

- [Class Diagram Desain SIA P08](../04_model_analisis/P08/SIA/P08_2406060_SIA_class_v01.drawio)
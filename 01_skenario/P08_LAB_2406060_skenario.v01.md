# Skenario P08 LAB

## Tujuan dan sumber

Berkas ini merangkum skenario LAB yang menjadi dasar perancangan class diagram desain P08. Isinya diturunkan dari skenario P05 LAB serta sequence diagram P07 dan tidak menambahkan use case, kebutuhan, aktor, status, atau aturan bisnis baru.

Sumber skenario terperinci:

- [Skenario P05 LAB](../04_model_analisis/P05/LAB/P05_2406060_LAB_usecase_v01.drawio)
- [Activity diagram P06 LAB](../04_model_analisis/P06/LAB/P06_2406060_LAB_activity_v01.drawio)
- [Sequence diagram P07 LAB](../04_model_analisis/P07/LAB/)

Use case yang dirujuk pada P08:

| ID | Use case | Aktor |
|---|---|---|
| LAB-UC03 | Ajukan Peminjaman | Peminjam (Mahasiswa atau Dosen) |
| LAB-UC11 | Catat Pengembalian Peralatan | Petugas Laboratorium |
| LAB-UC06 | Proses Keputusan Peminjaman | Petugas Laboratorium |

## LAB-UC03 Ajukan Peminjaman

**Tujuan:** Pengajuan peminjaman tercatat dan dapat diproses oleh petugas.

**Alur normal**

| Langkah | Kegiatan aktor | Respon sistem |
|---|---|---|
| 1 | Peminjam memilih peralatan yang akan dipinjam. | |
| 2 | | Sistem menjalankan Periksa Ketersediaan (LAB-UC04) melalui `periksaKetersediaan()`. |
| 3 | Peminjam mengisi tanggal pinjam, tanggal rencana kembali, dan keperluan peminjaman. | |
| 4 | | Sistem memeriksa kelengkapan isian dan menampilkan ringkasan pengajuan. |
| 5 | Peminjam mengirim pengajuan. | |
| 6 | | Sistem menyimpan pengajuan melalui `ajukan()` dengan status **Menunggu Keputusan** dan menampilkan `nomorPengajuan`. |

**Alur alternatif**

| Langkah | Kondisi/kegiatan | Respon sistem |
|---|---|---|
| 7–8 | Peralatan yang dipilih tidak tersedia (cabang langkah 2). | Sistem menampilkan pesan bahwa peralatan tidak tersedia dan pengajuan tidak dilanjutkan. |
| 9–10 | Isian pengajuan tidak lengkap (cabang langkah 4). | Sistem menampilkan pesan isian belum lengkap dan meminta Peminjam melengkapi isian. |
| 11–12 | Mahasiswa memilih cetak pada extension point **Bukti pengajuan tersedia** (extend LAB-UC05, kondisi `[mahasiswa memilih cetak]`). | Sistem menampilkan bukti pengajuan dengan nomor pengajuan. |

**Akhir:** Pengajuan berhasil jika tersimpan dengan status **Menunggu Keputusan**. Jika peralatan tidak tersedia atau isian tidak lengkap, pengajuan tidak tersimpan sebagai pengajuan berhasil.

## LAB-UC11 Catat Pengembalian Peralatan

**Tujuan:** Pengembalian tercatat dan status peminjaman serta kondisi peralatan terbarui.

**Prasyarat:** Peminjaman berstatus **Dipinjam**.

**Alur normal**

| Langkah | Kegiatan aktor | Respon sistem |
|---|---|---|
| 1 | Petugas memilih peminjaman yang akan dikembalikan. | |
| 2 | | Sistem menampilkan data peminjaman terpilih dan statusnya. |
| 3 | Petugas mengonfirmasi alat yang kembali dan jumlahnya. | |
| 4 | | Sistem menampung konfirmasi Petugas. |
| 5 | | Sistem memeriksa bahwa status peminjaman **Dipinjam**. |
| 6 | | Sistem menjalankan Periksa Kondisi Peralatan (LAB-UC12) melalui `periksaKondisi()`. |
| 7 | Petugas menyimpan pencatatan pengembalian. | |
| 8 | | Sistem menyimpan `tanggalKembali` dan `kondisiSaatKembali` melalui `catatPengembalian()` serta mengubah status peminjaman menjadi **Selesai**. |
| 9 | Petugas melihat konfirmasi. | |
| 10 | | Sistem menampilkan ringkasan pengembalian. |

**Alur alternatif**

| Langkah | Kondisi/kegiatan | Respon sistem |
|---|---|---|
| 11–12 | Status peminjaman bukan **Dipinjam** (cabang langkah 5). | Sistem menolak pencatatan dan menampilkan status peminjaman saat ini. |
| 13–14 | Kondisi **Rusak Ringan** atau **Rusak Berat** dicatat pada langkah 6. | Sistem tetap menyimpan pencatatan, menandai kondisi pada data peralatan, dan mencatat pengembalian tanpa denda. |
| 15–16 | Jumlah alat yang kembali tidak sesuai (cabang langkah 3). | Sistem meminta Petugas memeriksa kembali isian sebelum penyimpanan. |

**Akhir:** Jika berhasil, pengembalian tercatat dengan tanggal kembali dan kondisi peralatan serta status peminjaman menjadi **Selesai**. Jika status bukan **Dipinjam**, tidak ada pengembalian baru yang tercatat dan status tidak berubah. Keterlambatan dan denda belum dimodelkan.

## LAB-UC06 Proses Keputusan Peminjaman

**Tujuan:** Pengajuan peminjaman mendapat keputusan setuju atau tolak.

**Alur normal**

| Langkah | Kegiatan aktor | Respon sistem |
|---|---|---|
| 1 | Petugas membuka daftar pengajuan berstatus **Menunggu Keputusan**. | |
| 2 | | Sistem menampilkan daftar pengajuan tersebut. |
| 3 | Petugas memilih pengajuan dan menetapkan persetujuan. | |
| 4 | | Sistem memproses keputusan melalui `prosesKeputusan()`, mengubah status menjadi **Dipinjam** (disetujui), dan menampilkan konfirmasi. |

**Alur alternatif**

| Langkah | Kondisi/kegiatan | Respon sistem |
|---|---|---|
| 5–6 | Petugas menetapkan penolakan (cabang keputusan pada langkah 3). | Sistem mengubah status menjadi **Ditolak** dan menampilkan konfirmasi penolakan. |
| 7–8 | Pengajuan tidak ditemukan atau statusnya sudah berubah (cabang langkah 2). | Sistem menampilkan pesan bahwa pengajuan tidak dapat diproses; status tidak berubah. |

**Akhir:** Use case selesai jika pengajuan berstatus **Dipinjam** (disetujui) atau **Ditolak**. Jika pengajuan tidak dapat diproses, statusnya tidak berubah.

## Artefak P08 terkait

- [Class Diagram Desain LAB P08](../04_model_analisis/P08/LAB/P08_2406060_LAB_class_v01.drawio)
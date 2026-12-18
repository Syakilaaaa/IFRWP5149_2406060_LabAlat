# Laporan Praktikum Pertemuan 10
## Deployment Diagram: Dari Komponen ke Lingkungan Implementasi

- **Nama / NIM:** Syakila Nurul Ijati / 2406060
- **Kelas:** TI-B
- **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
- **Tanggal:** 18 Desember 2026

---

### 1. Tujuan Praktikum
1. Menentukan node dan execution environment studi kasus LAB dari peran pemakai dan penyedia interface pada component diagram Pertemuan 9, tanpa mengarang infrastruktur yang tidak ditetapkan dokumen (**Indikator 10.1**).
2. Menentukan artifact yang memanifestasikan setiap komponen Pertemuan 9 dengan manifestation satu berbanding satu dan nama artifact tanpa ekstensi berkas karangan (**Indikator 10.1**).
3. Menempatkan setiap artifact pada node dengan deployment relation beralasan tertulis, serta membedakan penempatan yang tertelusur ke dokumen dari contoh keputusan desain (**Indikator 10.1**).
4. Menggambar communication path antar node mengikuti arah dependensi komponen Pertemuan 9 dengan label generik tanpa nama protokol karangan (**Indikator 10.2**).
5. Menjelaskan mengapa node dan artifact basis data merupakan contoh keputusan desain yang tidak wajib digambar karena dokumen tidak menetapkan penyimpanan persisten (**Indikator 10.2**).
6. Menggambar deployment diagram SIA dari komponen Pertemuan 9 tugas sendiri, lalu melakukan pemeriksaan mandiri dan revisi diagram LAB berdasarkan checklist Bagian C.4 serta mencatat perubahan pada logbook (**Indikator 10.1 dan 10.2**).

---

### 2. Ringkasan Artefak yang Dihasilkan

| No | Studi Kasus | Lokasi & Nama Berkas | Komponen / Unsur Utama |
|---|---|---|---|
| 1 | Sistem Peminjaman & Pengembalian Peralatan Lab (LAB) | `04_model_analisis/P10/LAB/P10_2406060_LAB_deployment_v01.drawio` & `.png` | **Node:** `Perangkat Pengguna` (`<<device>>`), `Server Aplikasi` (`<<executionEnvironment>> Lingkungan Eksekusi Aplikasi`), `Server Basis Data` *(opsional)*<br>**Artifact:** `Antarmuka Peminjaman`, `Layanan Peminjaman`, `Layanan Peralatan`, `Basis Data LabAlat` *(contoh keputusan desain)* |
| 2 | Sistem Informasi Akademik (SIA) | `04_model_analisis/P10/SIA/P10_2406060_SIA_deployment_v01.drawio` & `.png` | **Node:** Node perangkat pemakai & Node penyedia layanan beserta execution environment<br>**Artifact:** Artifact manifestasi 1:1 dari komponen SIA Pertemuan 9 (`:Sistem Hasil Studi`, `Mahasiswa`, `Nilai Mata Kuliah`) |

---

### 3. Analisis dan Keputusan Desain

#### A. Studi Kasus LAB (`LabAlat`)
1. **Pemetaan Komponen Pertemuan 9 ke Artifact dan Node:**
   - **`Antarmuka Peminjaman`** → dimanifestasikan oleh artifact **`Antarmuka Peminjaman`** pada node **`Perangkat Pengguna` (`<<device>>`)**. Komponen antarmuka adalah titik masuk pemakai pada sequence Pertemuan 7 sehingga ditempatkan pada perangkat pemakai (nama perangkat tidak ditetapkan dokumen; penempatan ini keputusan desain contoh).
   - **`Pengelola Peminjaman`** → dimanifestasikan oleh artifact **`Layanan Peminjaman`** pada node **`Server Aplikasi`** di dalam **`<<executionEnvironment>> Lingkungan Eksekusi Aplikasi`**. Menyediakan layanan peminjaman untuk komponen antarmuka sehingga dijalankan pada node penyedia layanan.
   - **`Pengelola Peralatan`** → dimanifestasikan oleh artifact **`Layanan Peralatan`** pada node **`Server Aplikasi`** di dalam **`<<executionEnvironment>> Lingkungan Eksekusi Aplikasi`**. Menyediakan layanan peralatan untuk `Pengelola Peminjaman`; keduanya ditempatkan pada server aplikasi yang sama pada contoh ini.
   - **Tidak ada komponen** → artifact **`Basis Data LabAlat`** pada node **`Server Basis Data`** ditandai sebagai **contoh keputusan desain**. Dokumen tidak menetapkan penyimpanan persisten sehingga artifact ini tidak memanifestasikan komponen Pertemuan 9 dan node ini tidak wajib digambar.
2. **Keputusan Relasi & Topologi:**
   - **Manifestation (`<<manifest>>`):** Satu artifact mewujudkan tepat satu komponen Pertemuan 9 (1:1) agar ketertelusuran ke component diagram terbaca jelas tanpa menafsir ulang pengelompokan komponen.
   - **Deployment Relation (`<<deploy>>`):** Panah putus-putus berlabel `<<deploy>>` dari setiap artifact ke batas node penampungnya agar penempatan dinyatakan eksplisit, bukan hanya tersirat dari *containment*.
   - **Communication Path:** Garis penghubung berlabel generik **`jalur komunikasi`** dari `Perangkat Pengguna` ke `Server Aplikasi` (mengikuti arah dependensi `Antarmuka Peminjaman` ke `Layanan Peminjaman`) dan dari `Server Aplikasi` ke `Server Basis Data` (hanya karena node basis data contoh ikut digambar), tanpa nama protokol karangan.
   - **Larangan:** `Bukti Pengajuan` dan `Laporan Peminjaman` tidak digambar sebagai artifact.

#### B. Tugas SIA (`Akademik`)
1. **Prinsip Pemetaan & Penempatan:**
   - Dibangun dari component diagram SIA Pertemuan 9 milik sendiri (komponen antarmuka dari `:Sistem Hasil Studi` serta komponen pengelola class `Mahasiswa` dan `Nilai Mata Kuliah`).
   - Node perangkat pemakai dan node penyedia layanan (dengan `<<executionEnvironment>>`) diturunkan dari peran pemakai dan penyedia interface; nama node dan nama artifact tanpa ekstensi berkas karangan ditandai sebagai keputusan desain beralasan tertulis.
   - Relasi `<<manifest>>` (1:1), `<<deploy>>` dari setiap artifact ke batas node penampungnya, serta communication path generik digambar mengikuti arah dependensi komponen Pertemuan 9.
2. **Batasan Desain & Keputusan Terbuka:**
   - **`KHS`** tidak digambar
# Laporan Praktikum Pertemuan 8
## Class Diagram Desain: Dari Kebutuhan dan Skenario ke Model Desain

- **Nama / NIM:** Syakila Nurul Ijati / 2406060
- **Kelas:** TI-B
- **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
- **Tanggal:** 04 Desember 2026

---

### 1. Tujuan Praktikum
1. Menentukan class, atribut, method, dan visibility (`-` private untuk atribut, `+` public untuk method) dari dokumen kebutuhan, tabel skenario, serta sequence diagram Pertemuan 7.
2. Menentukan relasi association dan composition beserta multiplisitas dan alasan tertulisnya.
3. Membedakan association, aggregation, dan composition dengan uji ketergantungan daur hidup, serta menjelaskan ketiadaan aggregation dan generalization class pada studi kasus LAB.
4. Mengelompokkan class ke dalam package (`LabAlat` dan `Akademik`) serta menuliskan satu baris responsibility untuk setiap class.
5. Melakukan pemeriksaan mandiri menggunakan checklist Bagian C.4 dan mencatat hasil revisi pada logbook praktikum[cite: 2].

---

### 2. Ringkasan Artefak yang Dihasilkan

| No | Studi Kasus | Package | Lokasi & Nama Berkas | Komponen Utama |
|---|---|---|---|---|
| 1 | Sistem Peminjaman & Pengembalian Peralatan Lab (LAB) | `LabAlat` | `04_model_analisis/P08/LAB/P08_2406060_LAB_class_v01.drawio` & `.png` | **Class:** `Peralatan`, `Peminjaman`, `Pengembalian`<br>**Enumeration:** `StatusPeminjaman`, `KondisiPeralatan` |
| 2 | Sistem Informasi Akademik (SIA) | `Akademik` | `04_model_analisis/P08/SIA/P08_2406060_SIA_class_v01.drawio` & `.png` | **Class:** `Mahasiswa`, `Nilai Mata Kuliah`<br>**Enumeration:** `StatusPublikasi` |

---

### 3. Analisis dan Keputusan Desain

#### A. Studi Kasus LAB (`LabAlat`)
1. **Pemetaan Class, Atribut, dan Method:**
   - **`Peralatan`**: memiliki atribut `- ketersediaan: boolean`, `- kondisi: KondisiPeralatan`, `- keadaan: boolean`, serta method `+ tambah(): void`, `+ ubah(): void`, `+ hapus(): void`, `+ periksaKetersediaan(): boolean`, dan `+ periksaKondisi(): KondisiPeralatan`.
   - **`Peminjaman`**: memiliki atribut `- nomorPengajuan: String` (ditambahkan pada tahap desain berdasarkan Tabel 5.1 langkah 6) dan `- status: StatusPeminjaman`, serta method `+ ajukan(): void` dan `+ prosesKeputusan(): void` dengan aturan bisnis *"pengembalian hanya bila status Dipinjam; berakhir Selesai"*.
   - **`Pengembalian`**: memiliki atribut `- tanggalKembali: Date` dan `- kondisiSaatKembali: KondisiPeralatan`, serta method `+ catatPengembalian(): void`[cite: 9].
2. **Keputusan Relasi & Multiplisitas:**
   - **Association (`Peminjaman` ke `Peralatan`, label *merujuk peralatan yang dipinjam*):** Multiplisitas **`1`** di ujung `Peralatan` dan **`0..*`** di ujung `Peminjaman`. Satu peminjaman menunjuk tepat satu peralatan (`1`) sesuai Tabel 5.1 langkah 1, 2, dan 6; satu peralatan dapat dirujuk oleh banyak peminjaman sepanjang waktu (`0..*`) setelah dikembalikan. Peralatan tetap berdiri mandiri di luar transaksi peminjaman.
   - **Composition (`Peminjaman` ke `Pengembalian`, label *mencatat pengembalian dari*):** Multiplisitas **`1`** di ujung `Peminjaman` dan **`0..1`** di ujung `Pengembalian`. Berdasarkan uji ketergantungan daur hidup, pengembalian tidak bermakna tanpa peminjaman yang dikembalikannya. Satu peminjaman memiliki paling banyak satu pengembalian (`0..1`) saat berstatus `Dipinjam` dan mengakhirinya menjadi `Selesai`.
   - **Ketiadaan Aggregation & Generalization:** Tidak ada pasangan class dengan hubungan keseluruhan-bagian yang longgar pada kasus LAB sehingga aggregation tidak dipaksakan. Generalization aktor (`Mahasiswa` dan `Dosen` ke `Peminjam`) serta generalization use case Pertemuan 4 tidak disalin menjadi generalization class[cite: 10, 11].

#### B. Tugas SIA (`Akademik`)
1. **Pemetaan Class, Atribut, dan Method:**
   - **`Mahasiswa`**: memiliki atribut data induk mahasiswa (`- nim: String`, `- nama: String`, `- prodi: String`) dan method `+ tambah(): void`, `+ ubah(): void`, `+ hapus(): void`.
   - **`Nilai Mata Kuliah`**: memiliki atribut `- nilai: int` dan `- statusPublikasi: StatusPublikasi` (`Belum Terpublikasi`, `Terpublikasi`), serta method `+ inputNilai(nilai: int): void` dan `+ publikasikan(): void`[cite: 8, 14].
2. **Keputusan Relasi & Batasan Desain:**
   - **Association (`Nilai Mata Kuliah` ke `Mahasiswa`, label *nilai milik mahasiswa*):** Multiplisitas **`1`** di ujung `Mahasiswa` dan **`0..*`** di ujung `Nilai Mata Kuliah`. Satu nilai adalah nilai milik tepat satu mahasiswa (`1`), dan satu mahasiswa dapat memiliki nol atau banyak nilai dari mata kuliah yang diambilnya (`0..*`).
   - **Larangan & Keputusan Terbuka:** `KHS` tidak digambar sebagai kotak class karena merupakan dokumen keluaran hasil baca atas data `Mahasiswa` dan `Nilai Mata Kuliah`. `Kalender Akademik` tetap ditandai sebagai keputusan terbuka sebagaimana pada Pertemuan 7[cite: 14, 15].

---

### 4. Logbook Pemeriksaan Mandiri dan Catatan Revisi

Pemeriksaan kualitas artefak dilakukan berdasarkan 10 butir checklist Bagian C.4 (tersimpan pada `00_administrasi/P08_checklist_class_diagram.md`). Adapun catatan revisi mandiri selama pengerjaan adalah sebagai berikut:

| Tahap / Versi | Artefak | Perubahan yang Dilakukan | Alasan Perubahan |
|---|---|---|---|
| Tahap 1 -> Final `v01` | LAB Class Diagram | Menambahkan atribut `- nomorPengajuan: String` pada class `Peminjaman` serta melengkapi tipe data setiap atribut dan tipe kembalian setiap method. | Menelusuri Tabel 5.1 langkah 6 (nomor pengajuan) dan memenuhi standar notasi bertipe OMG UML 2.5.1. |
| Tahap 2 -> Final `v01` | LAB Class Diagram | Memastikan garis relasi `Peminjaman`–`Pengembalian` menggunakan berlian hitam penuh (*composition*) dengan multiplisitas `1` dan `0..1`, serta menambahkan catatan alasan dan responsibility. | Menggambarkan ketergantungan daur hidup yang kuat (pengembalian bergantung pada peminjaman) sesuai Tabel 8.4 dan 8.5. |
| Draft -> Final `v01` | SIA Class Diagram | Memastikan `KHS` tidak dimodelkan sebagai class, menambahkan parameter `(nilai: int)` pada `inputNilai`, serta mengelompokkan class dalam package `Akademik`. | Mematuhi cakupan Tabel 9.5 dan konsistensi label pesan pada sequence diagram SIA-UC08 Pertemuan 7[cite: 7, 9, 10, 11, 13, 14, 15]. |
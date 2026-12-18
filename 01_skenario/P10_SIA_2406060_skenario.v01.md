# Skenario P10 SIA

## Tujuan dan sumber

Berkas ini merangkum skenario dan acuan implementasi Sistem Informasi Akademik (SIA) yang menjadi dasar penyusunan deployment diagram P10. Isinya diturunkan dari component diagram SIA P09, class diagram dan package Akademik P08, serta ketentuan Tabel 10.3 pada Jobsheet P10 tanpa menambahkan komponen, interface, infrastruktur, protokol, atau aturan bisnis baru.

Sumber rujukan:

- Component diagram SIA P09 (sumber komponen antarmuka `:Sistem Hasil Studi` serta pengelola `Mahasiswa` dan `Nilai Mata Kuliah`)
- Class diagram dan package Akademik P08 (`04_model_analisis/P08/SIA/`)
- Jobsheet Praktikum Pertemuan 10 (OMG UML 2.5.1, Modul 11 RPS IFRWP5149, Tabel 10.3)

Komponen dan pemetaan deployment yang dirujuk pada P10 SIA:

| Komponen P09 | Artifact | Node penampung | Catatan dokumen |
|---|---|---|---|
| Sistem Hasil Studi | Antarmuka Hasil Studi | Perangkat Pengguna (`<<device>>`) | Contoh keputusan desain; titik masuk pemakai, nama perangkat tidak ditetapkan dokumen |
| Pengelola Mahasiswa | Layanan Mahasiswa | Server Aplikasi (`Lingkungan Eksekusi Aplikasi`) | Contoh keputusan desain; manifestation 1:1 ke komponen P09 |
| Pengelola Nilai Mata Kuliah | Layanan Nilai Mata Kuliah | Server Aplikasi (`Lingkungan Eksekusi Aplikasi`) | Contoh keputusan desain; manifestation 1:1 ke komponen P09 |
| Tidak ada komponen | Basis Data Akademik (contoh keputusan desain) | Server Basis Data (contoh keputusan desain) | Tidak wajib digambar; dokumen tidak menetapkan penyimpanan persisten |

## Ketentuan penempatan dan relasi

**Tujuan:** Menempatkan komponen SIA P09 ke lingkungan implementasi dengan alasan tertulis dan ketertelusuran ke dokumen.

**Aturan utama**

| Aspek | Ketentuan pada P10 SIA |
|---|---|
| Manifestation | Panah `<<manifest>>` satu berbanding satu dari artifact ke komponen P09; nama artifact tanpa ekstensi berkas karangan |
| Deployment relation | Panah `<<deploy>>` dari setiap artifact ke batas node penampungnya beserta alasan tertulis |
| Execution environment | `<<executionEnvironment>>` bernama `Lingkungan Eksekusi Aplikasi` di dalam `Server Aplikasi` tanpa nama produk karangan |
| Communication path | Garis antar node berlabel generik (`jalur komunikasi`) mengikuti arah dependensi komponen P09, tanpa nama protokol karangan |
| Larangan & keputusan terbuka | `KHS` bukan artifact (dokumen keluaran hasil baca atas `Mahasiswa` dan `Nilai Mata Kuliah`); `Kalender Akademik` tetap keputusan terbuka (bukan artifact/node) |

## Tahapan penyusunan diagram SIA

**Alur kerja bertahap**

| Tahap | Fokus | Keluaran |
|---|---|---|
| Langkah 1–2 | Node dan execution environment | `Perangkat Pengguna` (`<<device>>`), `Server Aplikasi` (`Lingkungan Eksekusi Aplikasi`), dan `Server Basis Data` *(opsional)* |
| Langkah 3 | Artifact dan manifestation | Penempatan artifact serta panah `<<manifest>>` ke komponen P09 |
| Langkah 4 | Deployment relation & communication path | Panah `<<deploy>>` dan jalur komunikasi generik antar node |
| Langkah 5–6 | Review checklist & logbook | Pemeriksaan Bagian C.4, konfirmasi ketiadaan `KHS` & `Kalender Akademik`, dan penyimpanan berkas |

## Artefak P10 SIA terkait

- [Deployment Diagram SIA Final](../04_model_analisis/P10/SIA/P10_2406060_SIA_deployment_v01.drawio)
- [Ekspor PNG SIA Final](../04_model_analisis/P10/SIA/P10_2406060_SIA_deployment_v01.png)[cite: 14, 15, 19, 23, 24]
# Skenario P10 LAB

## Tujuan dan sumber

Berkas ini merangkum skenario dan acuan implementasi LAB yang menjadi dasar penyusunan deployment diagram P10. Isinya diturunkan dari component diagram P09, class diagram dan package LabAlat P08, serta ketentuan deployment diagram pada Jobsheet P10 tanpa menambahkan komponen, interface, infrastruktur, protokol, atau aturan bisnis baru.

Sumber rujukan:

- Component diagram LAB P09 (sumber komponen dan interface)
- Class diagram dan package LabAlat P08 (`04_model_analisis/P08/LAB/`)
- Jobsheet Praktikum Pertemuan 10 (OMG UML 2.5.1, Modul 11 RPS IFRWP5149)

Komponen dan pemetaan deployment yang dirujuk pada P10:

| Komponen P09 | Artifact | Node penampung | Catatan dokumen |
|---|---|---|---|
| Antarmuka Peminjaman | Antarmuka Peminjaman | Perangkat Pengguna (`<<device>>`) | Contoh keputusan desain; nama perangkat tidak ditetapkan dokumen |
| Pengelola Peminjaman | Layanan Peminjaman | Server Aplikasi (`Lingkungan Eksekusi Aplikasi`) | Contoh keputusan desain; satu artifact mewujudkan satu komponen |
| Pengelola Peralatan | Layanan Peralatan | Server Aplikasi (`Lingkungan Eksekusi Aplikasi`) | Contoh keputusan desain; satu artifact mewujudkan satu komponen |
| Tidak ada komponen | Basis Data LabAlat (contoh keputusan desain) | Server Basis Data (contoh keputusan desain) | Tidak wajib digambar; dokumen tidak menetapkan penyimpanan persisten |

## Ketentuan penempatan dan relasi

**Tujuan:** Menempatkan komponen P09 ke lingkungan implementasi dengan ketertelusuran eksplisit ke dokumen.

**Aturan utama**

| Aspek | Ketentuan pada P10 |
|---|---|
| Manifestation | Panah `<<manifest>>` satu berbanding satu dari artifact ke komponen P09; nama artifact tanpa ekstensi berkas karangan |
| Deployment relation | Panah `<<deploy>>` dari setiap artifact ke batas node penampungnya beserta alasan tertulis |
| Execution environment | `<<executionEnvironment>>` bernama `Lingkungan Eksekusi Aplikasi` di dalam `Server Aplikasi` tanpa nama produk karangan |
| Communication path | Garis antar node berlabel generik (`jalur komunikasi`) mengikuti arah dependensi komponen P09, tanpa nama protokol karangan |
| Larangan | `Bukti Pengajuan` dan `Laporan Peminjaman` tidak digambar sebagai artifact; nama server, protokol, dan produk basis data tidak ditulis seolah ditetapkan dokumen |

## Tahapan penyusunan diagram LAB

**Alur kerja bertahap**

| Tahap | Fokus | Keluaran |
|---|---|---|
| Tahap 1 | Node dan execution environment | `Perangkat Pengguna`, `Server Aplikasi` (`Lingkungan Eksekusi Aplikasi`), dan `Server Basis Data` |
| Tahap 2 | Artifact dan manifestation | Penempatan artifact serta panah `<<manifest>>` ke komponen P09 |
| Tahap 3 | Deployment relation dan communication path | Panah `<<deploy>>` dan jalur komunikasi generik antar node |
| Final | Review checklist & logbook | Revisi sesuai Bagian C.4 dan pencatatan perubahan pada logbook |

## Artefak P10 terkait

- [Deployment Diagram LAB Tahap 3](../04_model_analisis/P10/LAB/P10_2406060_LAB_deployment_tahap3.drawio)
- [Deployment Diagram LAB Final](../04_model_analisis/P10/LAB/P10_2406060_LAB_deployment_v01.drawio)
- [Ekspor PNG Final](../04_model_analisis/P10/LAB/P10_2406060_LAB_deployment_v01.png)
```[cite: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11]
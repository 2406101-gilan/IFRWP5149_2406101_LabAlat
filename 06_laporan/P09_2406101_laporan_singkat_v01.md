# LAPORAN SINGKAT PRAKTIKUM PERTEMUAN 9

**Component Diagram: dari Class dan Package ke Komponen Perangkat Lunak**

Mata kuliah IFRWP5149, Praktikum Analisis dan Desain Berorientasi Objek


---

## 1. Tujuan

Mahasiswa mampu menentukan komponen perangkat lunak dari package dan class diagram Pertemuan 8 serta objek antarmuka sequence Pertemuan 7, menentukan provided dan required interface, menghubungkannya dengan assembly connector dan port, serta menentukan dependensi antar komponen beserta alasan tertulisnya. Hasilnya berupa component diagram studi kasus LAB, component diagram tugas SIA, dan logbook.

## 2. Dasar Teori Singkat

Component diagram menunjukkan bagian-bagian perangkat lunak sebagai komponen, layanan yang disediakan dan dibutuhkan setiap komponen melalui interface, serta dependensi antar komponen. Diagram ini digambar untuk satu sistem dan tidak menyalin class diagram apa adanya, karena komponen mengelompokkan class yang tanggung jawabnya satu kesatuan. Notasi mengikuti OMG UML 2.5.1:

| Unsur | Notasi | Keterangan |
| --- | --- | --- |
| Komponen | Kotak `<<component>>` dengan ikon di kanan atas | Bagian perangkat lunak |
| Provided interface | Bola | Layanan yang disediakan penyedia |
| Required interface | Soket | Layanan yang dibutuhkan pemakai |
| Assembly connector | Soket dipasangkan ke bola | Menghubungkan kebutuhan dengan penyediaan |
| Port | Kotak kecil pada batas komponen | Titik interface masuk atau keluar komponen |
| Dependency | Panah putus-putus `<<dependency>>` | Arah dari komponen pemakai ke penyedia |

Dokumen keluaran (Bukti Pengajuan, Laporan Peminjaman, KHS) bukan komponen, dan artifact serta manifestation belum digambar pada pertemuan ini.

## 3. Hasil Studi Kasus LAB

Komponen diturunkan dari package LabAlat (Pertemuan 8) dan objek antarmuka :Sistem Peminjaman (Pertemuan 7). Gambar dibuat bertahap: tahap 1 komponen, tahap 2 interface, tahap 3 assembly connector, port, dan dependency.

| Komponen | Sumber | Menyediakan | Membutuhkan |
| --- | --- | --- | --- |
| Antarmuka Peminjaman | Objek :Sistem Peminjaman | - | Layanan Peminjaman |
| Pengelola Peminjaman | Class Peminjaman dan Pengembalian, package LabAlat | Layanan Peminjaman | Layanan Peralatan |
| Pengelola Peralatan | Class Peralatan, package LabAlat | Layanan Peralatan | - |

| Interface | Operasi |
| --- | --- |
| Layanan Peminjaman | `ajukan()`, `prosesKeputusan()`, `catatPengembalian()` |
| Layanan Peralatan | `tambah()`, `ubah()`, `hapus()`, `periksaKetersediaan()`, `periksaKondisi()` |

Port digambar pada batas kiri Pengelola Peminjaman. Dependency: Antarmuka Peminjaman → Pengelola Peminjaman dan Pengelola Peminjaman → Pengelola Peralatan.

![Component diagram LAB](LAB/P09_NIM_LAB_component_v01.png)

*Gambar 1. Component diagram LAB (final)*

## 4. Hasil Tugas SIA

Komponen diturunkan dari package Akademik (class Mahasiswa dan Nilai Mata Kuliah, Pertemuan 8) dan objek antarmuka :Sistem Hasil Studi (Pertemuan 7). Class dipisah menjadi dua komponen pengelola karena Mahasiswa ada mandiri, sedangkan Nilai Mata Kuliah terkait dengan Mahasiswa.

| Komponen | Sumber | Menyediakan | Membutuhkan |
| --- | --- | --- | --- |
| Antarmuka Hasil Studi | Objek :Sistem Hasil Studi | - | Layanan Nilai |
| Pengelola Nilai | Class Nilai Mata Kuliah, package Akademik | Layanan Nilai | Layanan Mahasiswa |
| Pengelola Mahasiswa | Class Mahasiswa, package Akademik | Layanan Mahasiswa | - |

| Interface | Operasi |
| --- | --- |
| Layanan Nilai | `inputNilai(nilai: int)`, `publikasikan()` |
| Layanan Mahasiswa | `tambah()`, `ubah()`, `hapus()` |

Port digambar pada batas kiri Pengelola Nilai sebagai penyedia utama. Dependency: Antarmuka Hasil Studi → Pengelola Nilai dan Pengelola Nilai → Pengelola Mahasiswa. KHS bukan komponen karena merupakan dokumen keluaran hasil baca, dan Kalender Akademik tetap keputusan terbuka.

![Component diagram SIA](SIA/P09_NIM_SIA_component_v01.png)

*Gambar 2. Component diagram SIA (final)*

## 5. Pembahasan

1. **Pengelompokan komponen.** Pada LAB, Peminjaman dan Pengembalian dijadikan satu komponen karena Pengembalian terikat composition pada Peminjaman, sedangkan Peralatan menjadi komponen sendiri karena ada mandiri di luar peminjaman. Pada SIA, pola yang sama dipakai untuk Nilai Mata Kuliah dan Mahasiswa.
2. **Interface.** Operasi setiap interface ditulis sama persis dengan method class Pertemuan 8, tanpa fungsi baru. Nama interface sama pada bola dan soket agar pasangannya terbaca.
3. **Arah dependency.** Panah selalu dari komponen yang membutuhkan layanan ke komponen yang menyediakannya, sehingga komponen penyedia mandiri (Pengelola Peralatan dan Pengelola Mahasiswa) tidak bergantung pada komponen lain.
4. **Pemeriksaan.** Kedua diagram diperiksa dengan checklist C.4 (operasi interface, arah dependency, port, dan ketiadaan komponen terlarang) dan tidak ditemukan penyimpangan. Perbaikan yang dilakukan hanya pada tampilan label `<<dependency>>` dan ukuran kotak komponen, tercatat pada logbook.
5. **Keterbatasan.** Dependency Pengelola Nilai → Pengelola Mahasiswa bertumpu pada hubungan Nilai Mata Kuliah dengan Mahasiswa pada class diagram Pertemuan 8 dan perlu dicocokkan dengan diagram milik sendiri.

## 6. Kesimpulan

Component diagram LAB dan SIA berhasil disusun dengan tiga komponen masing-masing, dua interface dengan operasi yang tertelusur ke method Pertemuan 8, assembly connector, satu port, dan dua dependency yang arahnya dari pemakai ke penyedia. Setiap keputusan pengelompokan, nama interface, dan arah dependency memiliki alasan tertulis pada logbook.

## 7. Berkas Pendukung

| Berkas | Keterangan |
| --- | --- |
| `LAB/P09_NIM_LAB_component_tahap1.drawio` dan `.png` | LAB tahap 1: komponen |
| `LAB/P09_NIM_LAB_component_tahap2.drawio` dan `.png` | LAB tahap 2: interface |
| `LAB/P09_NIM_LAB_component_v01.drawio` dan `.png` | LAB final |
| `SIA/P09_NIM_SIA_component_v01.drawio` dan `.png` | SIA final |
| `P09_NIM_logbook.md` | Logbook |

## Referensi

- Object Management Group. (2017). *OMG Unified Modeling Language, Version 2.5.1*.
- Jobsheet Praktikum Pertemuan 9, 8, 7, dan 5 IFRWP5149.
- Institut Teknologi Garut. (2026). *RPS IFRWP5149, Praktikum Analisis dan Desain Berorientasi Objek*.
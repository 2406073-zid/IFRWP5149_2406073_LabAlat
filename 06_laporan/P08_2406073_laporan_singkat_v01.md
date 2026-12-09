# Laporan Singkat P08

**Nama:** Mochamad Zidane Bahtiar  
**NIM:** 2406073

## Tujuan

Menyusun class diagram desain untuk menggambarkan struktur class, atribut, method, dan relasi pada sistem LAB dan SIA.

## Hasil Pekerjaan

Class diagram LAB memodelkan `Peralatan`, `Peminjaman`, `Pengembalian`, serta enumerasi `KondisiPeralatan` dan `StatusPeminjaman`. Kelas `Peminjam` menjadi kelas abstrak dengan turunan `Mahasiswa` dan `Dosen`. Keduanya memiliki atribut khusus dan method pengajuan; Mahasiswa juga memiliki method cetak bukti pengajuan. Kelas `PetugasLaboratorium` memiliki atribut identitas, nama, dan nomor telepon, serta method untuk mengelola peralatan, memproses keputusan, dan mencatat pengembalian.

Relasi LAB meliputi asosiasi Peminjaman-Peralatan, komposisi Peminjaman-Pengembalian, generalisasi Mahasiswa dan Dosen ke Peminjam, asosiasi PetugasLaboratorium-Peralatan dengan kardinalitas 1 ke banyak, serta asosiasi PetugasLaboratorium-Pengembalian dengan kardinalitas 1 ke 1. Asosiasi Peminjam-Peralatan juga ditampilkan dengan kardinalitas banyak ke banyak untuk peminjaman dari waktu ke waktu.

Class diagram SIA memodelkan class domain akademik beserta atribut, method, dan relasinya sesuai kebutuhan sistem.

## Kesimpulan

Class diagram P08 merangkum struktur data dan tanggung jawab class yang menjadi dasar desain sistem LAB dan SIA. Relasi dan kardinalitas digunakan untuk menjelaskan keterkaitan antarobjek dalam model.

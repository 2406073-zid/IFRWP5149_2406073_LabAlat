# Laporan Singkat P07

**Nama:** Mochamad Zidane Bahtiar  
**NIM:** 2406073

## Tujuan

Memodelkan interaksi objek dalam sistem Laboratorium (LAB) dan Sistem Informasi Akademik (SIA) menggunakan sequence diagram.

## Hasil Pekerjaan

Sequence diagram LAB menggambarkan pengajuan peminjaman, pemrosesan keputusan, dan pencatatan pengembalian. Pada proses pengajuan, Peminjam memilih peralatan, sistem memeriksa ketersediaan dan kelengkapan data, lalu menyimpan pengajuan dengan status *Menunggu Keputusan*. Diagram menunjukkan alur alternatif saat peralatan tidak tersedia atau isian belum lengkap, serta opsi cetak bukti pengajuan untuk Mahasiswa.

Sequence pengembalian menggambarkan pencatatan tanggal kembali dan kondisi peralatan. Sequence keputusan menggambarkan pemrosesan pengajuan oleh petugas laboratorium.

Sequence diagram SIA menggambarkan interaksi untuk input nilai mata kuliah dan melihat KHS, termasuk komunikasi antara aktor, sistem, dan objek terkait.

## Kesimpulan

Sequence diagram P07 menjelaskan urutan pesan dan respons antarobjek untuk fungsi utama LAB dan SIA, termasuk alur alternatif yang diperlukan.

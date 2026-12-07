# Hasil pengujian aktual

Nama proyek: Buku Tamu Kampus  
Identitas: Farrel Hernawan, A12.2025.07397  
Waktu pemeriksaan: 2026-12-04T12:22:07+00:00 (UTC)  
Lingkungan: Windows, PHP 8.2.12 CGI/CLI, mbstring aktif; tanpa server jaringan.  
Jenis bukti: pengujian saat paket dibuat; perlu diulang oleh mahasiswa pada Apache XAMPP sendiri.

Semua berkas PHP lolos pemeriksaan sintaks `php -l`. Sebanyak 44 pemeriksaan berikut benar-benar dijalankan dan lulus. Pengujian browser dilakukan dengan Chrome melalui Playwright dan respons PHP CGI langsung dalam profil terpisah. Routing browser memasok respons CGI tanpa server jaringan; Apache localhost belum diuji.

| ID | Masukan / tindakan | Harapan | Hasil aktual | Status | Cara |
| --- | --- | --- | --- | --- | --- |
| LINGKUNGAN | cek-lingkungan.php | PHP 8.x; mbstring tersedia | HTTP 200; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W10-01 | jumlah=1; status=aktif | Jumlah pesan: 1; Form siap. | HTTP 200; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W10-02 | jumlah=3; status=aktif | Jumlah pesan: 3; Form siap. | HTTP 200; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W10-03 | jumlah=3; status=tutup | Jumlah pesan: 3; Form ditutup. | HTTP 200; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W10-DIAGNOSIS | Titik koma dihapus pada salinan sementara | Pemeriksaan sintaks gagal, lalu pulihkan | PHP -l mendeteksi Parse error; salinan dihapus; file asli tetap valid | L | PHP CLI |
| W10-PENERIMA | POST contoh Rani | Penerima terbuka; data belum dibaca | HTTP 200; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W11-01 | Nama Rani | Nama: Rani | HTTP 200; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W11-02 | Nama dengan spasi tepi | Nama menjadi Rani | HTTP 200; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W11-03 | GET penerima satu kolom | 405 | HTTP 405; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W11-04 | Kunci nama diganti nama_lengkap | Nama kosong pada versi belajar | HTTP 200; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W11-05 | Rani; email valid; Halo kampus | Tiga nilai tampil | HTTP 200; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W11-06 | Pesan <b>Halo</b> | Tag diencode | HTTP 200; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W11-07 | Pesan dua baris | Baris baru dalam respons | HTTP 200; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W11-08 | GET penerima tiga kolom | 405 dan Allow POST | HTTP 405 | L | PHP CGI langsung |
| W12-01 | Rani; email valid; Halo kampus | 200 dan tiga nilai tampil | HTTP 200; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W12-02 | nama='   '; lainnya valid | 422; satu kesalahan | HTTP 422; 1 kesalahan; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W12-03 | email='rani@'; lainnya valid | 422; satu kesalahan | HTTP 422; 1 kesalahan; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W12-04 | pesan='   '; lainnya valid | 422; satu kesalahan | HTTP 422; 1 kesalahan; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W12-05-80 | nama: 80 huruf A | 200 | HTTP 200 | L | PHP CGI langsung |
| W12-05-81 | nama: 81 huruf A | 422; satu kesalahan | HTTP 422; 1 kesalahan | L | PHP CGI langsung |
| W12-06-500 | pesan: 500 huruf A | 200 | HTTP 200 | L | PHP CGI langsung |
| W12-06-501 | pesan: 501 huruf A | 422; satu kesalahan | HTTP 422; 1 kesalahan | L | PHP CGI langsung |
| W12-07-120 | Email format valid sepanjang 120 | 200 | HTTP 200 | L | PHP CGI langsung |
| W12-07-121 | Email format valid sepanjang 121 | 422 | HTTP 422; 1 kesalahan | L | PHP CGI langsung |
| W12-08 | Pesan <b>Halo</b> | HTML diencode dan sukses | HTTP 200; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W12-09 | GET langsung | 405 dan Allow POST | HTTP 405; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W12-GABUNGAN | Nama spasi, email rani@, pesan Halo | 422; dua kesalahan | HTTP 422; 2 kesalahan; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W12-ARRAY-NAMA | nama berbentuk array | 400 tanpa warning | HTTP 400; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W12-ARRAY-EMAIL | email berbentuk array | 400 tanpa warning | HTTP 400; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W12-ARRAY-PESAN | pesan berbentuk array | 400 tanpa warning | HTTP 400; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W12-KUNCI-HILANG | POST tanpa kolom | 422; tiga kesalahan | HTTP 422; 3 kesalahan | L | PHP CGI langsung |
| W12-UTF8-80 | Nama 80 karakter é (160 byte) | 200; karakter multibita dihitung benar | HTTP 200 | L | PHP CGI langsung |
| W12-UTF8-81 | Nama 81 karakter é | 422 | HTTP 422; 1 kesalahan | L | PHP CGI langsung |
| W12-ENCODING-KUTIP | Nama mengandung tanda kutip dan ampersand | Karakter khusus diencode | HTTP 200; teks yang diperiksa sesuai | L | PHP CGI langsung |
| W12-PUT | Metode PUT | 405 dan Allow POST | HTTP 405 | L | PHP CGI langsung |
| W9-01 | Nama kosong; email/pesan valid | Submit ditahan browser | valueMissing=true; tetap di index.php | L | Browser Chrome dan CGI |
| W9-02 | Email rani | Format email ditolak browser | typeMismatch=true | L | Browser Chrome dan CGI |
| W9-03 | Klik ketiga label | Fokus pindah ke kendali yang sesuai | Ketiga pasangan label/input berfungsi | L | Browser Chrome dan CGI |
| W9-04 | Navigasi Tab dari Nama | Nama â†’ Email â†’ Pesan â†’ Kirim; fokus terlihat | nama â†’ email â†’ pesan â†’ BUTTON; outline=solid | L | Browser Chrome dan CGI |
| W9-05 | Viewport 360 piksel | Tanpa gulir horizontal | Konten muat dalam lebar 360 piksel | L | Browser Chrome dan CGI |
| BROWSER-NORMAL | Rani; rani@example.com; Halo kampus | POST 200 dan respons sukses | POST 200; Rani dan Halo kampus tampil | L | Browser Chrome dan CGI |
| BROWSER-GABUNGAN | Nama spasi; email rani@; pesan Halo; novalidate di DOM | 422 dengan dua kesalahan | HTTP 422; 2 kesalahan | L | Browser Chrome dan CGI |
| BROWSER-ENCODING | Pesan <b>Halo</b> dan baris kedua | Tag literal, tanpa elemen b; baris dipertahankan | <b>Halo</b> / Baris kedua; white-space=pre-wrap | L | Browser Chrome dan CGI |
| ATRIBUT-AKHIR | Muat ulang form asli | required/maxlength/name pulih; tanpa novalidate | Atribut akhir sesuai modul | L | Browser Chrome dan CGI |

## Catatan pengujian

- Pengujian CGI menjalankan PHP dengan REQUEST_METHOD, CONTENT_TYPE, CONTENT_LENGTH, serta payload POST dan memeriksa header Status, Allow, serta HTML respons. Tidak ada koneksi HTTP nyata ke Apache dalam pengujian paket.
- Percobaan minggu 10 dan kesalahan sintaks memakai salinan sementara; berkas asli kembali berisi jumlah 1 dan status aktif.
- Pengujian satu kolom minggu 11 menggunakan contoh terpisah, bukan penerima final.
- Perubahan novalidate pada pengujian browser hanya dilakukan pada DOM sementara. Memuat ulang form membuktikan berkas asli tetap memiliki required dan maxlength tanpa novalidate.
- Untuk mereplikasi pengujian server secara manual, ikuti halaman 31 modul pada salinan cadangan, kemudian pulihkan atribut.
- Hasil ini tidak membuktikan konfigurasi Apache milik mahasiswa; cek URL dan mbstring setelah menyalin ke htdocs.

## Bukti tampilan

Jika pengujian browser tersedia, folder ini memuat form desktop, form 360 piksel, respons normal, dua kesalahan server, dan pesan HTML literal. Gunakan sebagai hasil pemeriksaan paket; tambahkan screenshot dari localhost milikmu untuk pengumpulan kelas.

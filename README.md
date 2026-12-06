# WidgetPro

Widget foto untuk desktop Windows berbasis HTA (`mshta.exe`). Cukup taruh foto di folder `img`, lalu jalankan file `widget-pro.hta` tanpa perlu instalasi atau server tambahan.

## Fitur

- **Bingkai kotak 1:1 tanpa frame Windows** (`380x380` piksel). Foto ditampilkan utuh tanpa terpotong, dengan latar blur gelap di bagian yang kosong agar foto landscape maupun portrait tetap terlihat rapi.
- **Kontrol auto-hide dan transisi halus**. Tombol navigasi, judul foto, dan penghitung hanya muncul saat kursor diarahkan ke widget, lalu menghilang otomatis setelah diam.
- **Baca folder otomatis dan urut natural**. Memindai foto di folder `img/` dengan dukungan format `.jpg`, `.jpeg`, `.png`, `.gif`, `.bmp` (serta `.webp` jika sistem mendukung).
- **Cache thumbnail pintar (`img/.thumbs`)**. Foto kamera beresolusi besar otomatis diperkecil sekali untuk tampilan (`1024px`), galeri (`160px`), dan latar blur (`32px`) memakai komponen bawaan Windows (WIA).
- **Perbaikan orientasi EXIF otomatis**. Foto portrait dari kamera atau HP yang miring akibat tag orientasi EXIF diputar ke posisi tegak saat cache dibuat.
- **Sinkronisasi cache otomatis**. Cache dibuat ulang otomatis jika file foto diubah (dicek dari ukuran dan waktu ubah file), dan dibersihkan otomatis jika foto aslinya dihapus.
- **Panel galeri dan pengaturan**. Grid galeri memuat thumbnail secara bertahap (*lazy load*) hanya saat dibuka, dan pengaturan jeda slideshow (`3`, `5`, `10`, `30`, `60` detik) langsung tersimpan.
- **Ingat posisi dan status terakhir**. Posisi jendela, foto terakhir, jeda slideshow, dan status putar/jeda disimpan di `widget-pro.ini`.

## Cara Pakai

1. Pastikan ada folder bernama `img` di sebelah `widget-pro.hta`.
2. Masukkan foto-foto yang ingin ditampilkan ke dalam folder `img/`.
3. Klik dua kali `widget-pro.hta` untuk menjalankan widget.

Saat pertama kali dijalankan dengan foto baru, widget akan menyiapkan cache di folder tersembunyi `img/.thumbs` di latar belakang. Setelah selesai, pembukaan berikutnya akan langsung instan.

## Kontrol dan Pintasan

- **Drag area foto**: Menggeser posisi widget di layar.
- **Klik dua kali pada foto**: Membuka file foto asli menggunakan aplikasi penampil bawaan Windows.
- `Panah Kiri` / `Panah Kanan`: Foto sebelumnya / berikutnya.
- `Spasi`: Putar atau jeda slideshow.
- `G`: Buka atau tutup panel galeri.
- `R`: Muat ulang daftar foto dari folder `img/`.
- `Esc`: Menutup panel galeri atau pengaturan.

## Kustomisasi

Jika ingin mengubah ukuran jendela, nama folder foto, kualitas cache, atau jeda default, buka `widget-pro.hta` di editor teks dan ubah nilai pada objek `CFG` di bagian atas `<script>`.

## Kebutuhan Sistem

- Windows dengan dukungan HTML Application (`mshta.exe`) dan Windows Image Acquisition (`WIA`), yang sudah tersedia secara bawaan di Windows 7, 10, dan 11.

## Lisensi

Proyek ini dirilis di bawah lisensi [MIT](LICENSE).

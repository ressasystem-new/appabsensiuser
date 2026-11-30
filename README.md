# AppAbsensi — GitHub Pages

## Isi repositori

Simpan `index.html` langsung di folder utama (root) repositori GitHub AppAbsensi.

## Publikasi melalui GitHub Pages

1. Buka repositori GitHub AppAbsensi.
2. Unggah/ganti file `index.html` pada folder utama repositori.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/(root)`, lalu klik **Save**.
6. Buka URL GitHub Pages yang ditampilkan GitHub. Gunakan alamat HTTPS agar izin kamera dan GPS berfungsi.

## Fitur

- Kolom **Jenis Absensi** hanya menampilkan informasi; peserta tidak memilih Datang atau Pulang.
- Jenis absensi ditentukan otomatis berdasarkan jam kegiatan yang diatur admin pada AppMaster.
- Saat jadwal Datang aktif, tampilan otomatis menunjukkan **Absensi Datang**; saat jadwal Pulang aktif, tampilan berubah menjadi **Absensi Pulang**. Di luar jadwal, tombol pengiriman dinonaktifkan.
- Jadwal dan kunci lokasi dimuat ulang berkala (sekitar 20 detik), saat pengguna kembali ke halaman, serta diperiksa ulang langsung sebelum pengiriman. Perubahan admin pada jadwal, koordinat, atau radius karena itu segera diikuti tanpa peserta harus membuka tautan kegiatan baru.
- Jadwal Datang dan Pulang yang bertumpuk ditolak agar jenis absensi tidak ambigu.
- Google Apps Script menentukan ulang jenis absensi dari waktu server dan zona waktu kegiatan; nilai dari browser tidak dipercaya sebagai penentu jenis.
- Jika kunci lokasi diaktifkan, AppAbsensi mengambil GPS terbaru saat tombol **Kirim Absensi** ditekan dan membandingkannya dengan titik serta radius kegiatan. Backend juga memeriksa jaraknya.
- Saran sekolah ditampilkan sebagai daftar di bawah kolom **Asal Sekolah / Instansi**, bukan sebagai saran bawaan di atas keypad perangkat mobile.

Waktu mengikuti zona waktu kegiatan yang disimpan oleh AppMaster. Untuk kegiatan lama yang hanya mengaktifkan satu jenis absensi tanpa jadwal, jenis tunggal tersebut tetap didukung. Kegiatan lama dengan dua jenis tetapi tanpa konfigurasi jam perlu dibuat ulang dengan jadwal waktu agar sistem dapat menentukan jenis secara otomatis.

AppAbsensi dan AppMaster harus menggunakan deployment Google Apps Script yang sama dan telah diperbarui.


Membaca jadwal `HH:mm` dari backend dengan zona waktu yang disetel pada AppMaster.


## Perubahan tampilan terbaru

- Baris informasi teknis `Jadwal: ... | Waktu kegiatan ...` disembunyikan dari peserta.
- Logika pembacaan jadwal, penentuan otomatis Datang/Pulang, validasi waktu, dan pemeriksaan backend tetap berjalan seperti sebelumnya.

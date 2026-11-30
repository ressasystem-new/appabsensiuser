# AppAbsensi — GitHub Pages (Perbaikan pemuatan kegiatan)

Ganti `index.html` di root repositori AppAbsensi dengan file pada folder ini.

Pembaruan:
- Pemuatan kegiatan aktif dan daftar sekolah memakai JSONP untuk endpoint read-only `getMasterData`.
- Menghindari kegagalan pembacaan ContentService lintas domain dari GitHub Pages.
- Menampilkan pesan error yang lebih informatif jika callback JSONP tidak tersedia atau waktu tunggu habis.
- Mempertahankan tanggal kalender tanpa pergeseran zona waktu, autocomplete sekolah di bawah input, jadwal otomatis Datang/Pulang, dan kunci lokasi.

Backend `Code.gs` juga harus diperbarui ke versi yang disertakan agar menerima parameter `callback`. AppMaster tetap kompatibel karena tanpa callback backend mengirim JSON biasa.

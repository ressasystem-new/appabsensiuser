# Perbaikan AppAbsensi — Kompatibilitas API lama dan tampilan mobile

## Inti perbaikan
- Pemuatan kegiatan dikembalikan ke kontrak GET JSON yang dipakai AppAbsensi versi lama: `?action=getMasterData`.
- Tidak lagi menggunakan JSONP untuk membaca kegiatan. Ini kompatibel dengan `Code.gs` yang mengembalikan JSON biasa, dan juga kompatibel dengan backend versi JSONP yang tetap mengirim JSON saat parameter callback tidak diberikan.
- Endpoint POST `saveAttendance` tetap dipertahankan.
- CSS fallback mobile diperbaiki agar formulir tetap tertata ketika CDN Tailwind tidak tersedia.

## Pemasangan
1. Ekstrak ZIP ini.
2. Ganti file `index.html` pada repositori GitHub Pages AppAbsensi dengan file `index.html` di paket ini.
3. Commit perubahan.
4. Buka AppAbsensi dan lakukan hard refresh (Ctrl+F5 di desktop, atau bersihkan cache halaman di browser HP).

## Backend dan data
- URL `/exec` tetap memakai URL yang sudah tertanam pada aplikasi.
- Tidak perlu mengganti atau deploy ulang `Code.gs` untuk perbaikan ini.
- Jangan menghapus atau mengubah spreadsheet, sheet, ID kegiatan, folder Drive, maupun riwayat absensi.
- AppMaster tidak perlu diperbarui.

## Verifikasi yang telah dilakukan
- Pemeriksaan sintaks JavaScript.
- Simulasi browser mobile 390 px dengan endpoint GET JSON tiruan: nama kegiatan dan tanggal terbaca, daftar instansi terisi, dan tidak ada error JavaScript.
- Uji fallback CSS saat CDN eksternal diblokir: label tetap di atas input, form tetap satu kolom.

Pengujian langsung terhadap deployment Google Apps Script pengguna tetap perlu dilakukan setelah publikasi GitHub Pages.

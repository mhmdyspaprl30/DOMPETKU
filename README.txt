DOMPETKU - PROTOTIPE APLIKASI ANDROID OFFLINE

Isi:
- index.html: aplikasi pencatat pemasukan/pengeluaran
- manifest.webmanifest dan sw.js: dukungan instalasi PWA/offline saat di-host melalui HTTPS

Fitur:
- Catat transaksi manual: pemasukan/pengeluaran, nominal, kategori, tanggal, catatan
- Riwayat transaksi dan hapus transaksi
- Saldo awal dan saldo berjalan
- Laporan harian dan bulanan
- Grafik batang 7 hari terakhir
- Penyimpanan lokal browser (localStorage)

Catatan:
Ini belum APK Android. Untuk instalasi sebagai PWA, file harus di-host melalui HTTPS, lalu buka alamatnya di Chrome Android dan pilih menu > Tambahkan ke layar utama/Install.
Untuk APK native, proyek ini perlu dibungkus dengan Android WebView/Capacitor dan dibangun dengan Android SDK. Data localStorage berada di browser/app dan tidak tersinkron ke bank.

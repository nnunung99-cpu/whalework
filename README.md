# Whale Work – Template Editor & Thermal Print

Web app satu file (`index.html`), tanpa server dan tanpa instalasi paket. Data tersimpan di browser (localStorage).

## Menjalankan
1. **Paling mudah (disarankan):** taruh seluruh isi folder ini di hosting HTTPS statis (GitHub Pages, Netlify, dll). Buka alamatnya di **Chrome Android**, lalu menu ⋮ → *Tambahkan ke layar utama*. Web Bluetooth hanya aktif di alamat HTTPS.
2. Coba cepat: buka `index.html` langsung dari file manager. Editor, penyimpanan, preview, PNG/PDF jalan; Web Bluetooth belum tentu jalan dari `file://`.

## Menghubungkan printer (pilih sesuai jenis printer)
Jalur diatur di **Pengaturan Printer → Jalur cetak**.

| Jalur | Untuk printer | Catatan |
|---|---|---|
| **BLE langsung** | Printer thermal Bluetooth Low Energy | Langsung dari Chrome, tanpa aplikasi tambahan. Banyak printer 58 mm murah bertipe BLE. |
| **RawBT** | Printer Bluetooth Classic (SPP) | Pasang aplikasi RawBT, pasangkan printer di pengaturan Bluetooth Android, pilih di RawBT. Tombol Print membuka RawBT dengan data ESC/POS. Cocok untuk cetakan pendek (batas panjang tautan). |
| **Classic SPP (APK)** | Printer Bluetooth Classic | Butuh dibungkus jadi APK, lihat di bawah. |

Cara tahu tipe printer: kalau tidak muncul saat **Scan** di BLE, kemungkinan Classic. Gunakan RawBT atau APK.

## Membungkus jadi APK dengan Bluetooth Classic (Capacitor)
Dibuat di komputer yang punya Node.js dan Android Studio:
```
mkdir whalework-app && cd whalework-app
npm init -y
npm i @capacitor/core @capacitor/cli @capacitor/android cordova-plugin-bluetooth-serial
npx cap init WhaleWork id.whalework.app --web-dir=www
mkdir www && cp ../index.html ../manifest.json ../icon.svg www/
npx cap add android
npx cap sync
npx cap open android
```
Di `AndroidManifest.xml` pastikan ada izin `BLUETOOTH`, `BLUETOOTH_ADMIN`, `BLUETOOTH_CONNECT`, `BLUETOOTH_SCAN` (Android 12+ butuh izin runtime; plugin lama mungkin perlu ditambah/diganti plugin SPP yang lebih baru). Aplikasi otomatis memakai `window.bluetoothSerial` bila tersedia (jalur "Classic SPP").
Bagian APK ini belum diuji di perangkat nyata.

## Fitur
- Dashboard dengan thumbnail: Form Absen, Parking Ticket, ID CARD KASIR, Buat Template Baru, Template Saya, Riwayat Cetak, Pengaturan Printer.
- Editor visual: seret untuk pindah, tarik kotak pink di pojok untuk ubah ukuran; teks, kotak, garis, tabel (baris/kolom bebas), gambar/logo, barcode Code128, maskot paus, kolom info; font, warna, ketebalan garis; ukuran dokumen (mm); undo; urutan lapisan.
- Isi Data: Form Absen (nama, tanggal, tabel +/- baris & kolom) dan Parking Ticket (plat, nominal, nomor tiket otomatis {NO}, {TGL}, {JAM}).
- ID Card Kasir: buat/edit/duplikat/hapus, cari, cetak satu atau banyak, tampil/sembunyi password, opsi cetak password tersamar/asli/kosong, riwayat tidak menyimpan password.
- Cetak: ESC/POS raster 203 DPI, lebar 58 mm = 384 titik, margin, skala, kegelapan, kecepatan, salinan, dither/threshold/tegas, potong kertas, putar 90°, preview 1-bit sebelum cetak, tes cetak, export PNG/PDF.

## Catatan jujur
- QR Code belum ada; yang tersedia barcode Code128.
- Password kartu tersimpan di penyimpanan browser tanpa enkripsi (tidak ada di riwayat).

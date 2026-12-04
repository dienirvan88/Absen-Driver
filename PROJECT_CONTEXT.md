# AbsenDriver — Konteks & Spesifikasi Project

## 1. Tujuan Project
Aplikasi web **AbsenDriver** untuk menggantikan absensi kertas manual bagi pengemudi tunggal (**Arifin**, nomor plat **B 1712 WMW**). Pengemudi mencatat kehadiran secara real-time dari HP, sementara Admin memantau riwayat, lokasi GPS, ketercapaian jam kerja, serta perhitungan lembur otomatis dalam satu dasbor tersinkronisasi.

## 2. Arsitektur & Hosting
- **Frontend (`index.html`)**: Single-file HTML/CSS/JS mandiri menggunakan Tailwind CSS `3.4.17`, Chart.js `4.4.1`, dan Google Fonts (`Inter`).
- **Hosting**: GitHub Pages — https://dienirvan88.github.io/Absen-Driver/
- **Backend & Database (`Code.gs` + Google Sheets)**: Google Apps Script Web App (`doGet` & `doPost`) dengan 3 tab otomatis:
  - `Absensi`: Riwayat shift lengkap (`id`, `driverId`, `driverName`, `plate`, `date`, `clockIn`, `clockOut`, `note`, `createdAt`, `gpsIn`, `gpsOut`).
  - `StatusAktif`: Shift yang sedang berjalan (sinkronisasi tombol Absen Pulang, durasi, catatan, dan `gpsIn` antar-perangkat; kolom A–E).
  - `Pengaturan`: Konfigurasi terpusat (`dailyStandardHours`, `monthlyTargetHours`, `monthlyOvertimeRate`, `nightOvertimeRate`).

## 3. Pemisahan Akses (URL Parameter)
- **Mode Admin**: URL utama tanpa `mode=driver`. Akses penuh: koreksi manual, hapus riwayat, tambah pengemudi, ekspor CSV, dan tab *Aturan & Tarif*.
- **Mode Pengemudi**: URL dengan `?url=<APPS_SCRIPT_URL>&mode=driver`. Menyembunyikan koreksi manual, tombol hapus, tambah pengemudi, badge tarif, teks instruksi hapus, dan tab *Aturan & Tarif*; tetap memiliki Absen Cepat Real-Time, Catatan/Rute, dan riwayat dengan tombol urutkan tanggal.

## 4. Aturan Bisnis & Keputusan Teknis (Final)
- **Pengemudi**: Tunggal — Arifin (`B 1712 WMW`), tanpa data dummy awal.
- **Jam Kerja Standar**: 9 jam/hari; target bulanan **198 jam reguler/bulan** (hanya jam kerja `<= 21.00 WIB`).
- **Lembur Bulanan (`> 198 jam reguler`)**: Rp 15.000/jam (prorata per menit).
- **Lembur Malam (`> 21.00 WIB`)**: Rp 15.000/jam (prorata per menit). Jam setelah 21.00 tidak masuk hitungan dan tidak memotong target 198 jam reguler.
- **Periode Cutoff & Pembayaran**: Tanggal **3 bulan berjalan s/d tanggal 2 bulan berikutnya**, dibayar setiap **tanggal 3** (mencegah double counting di tanggal 2).
- **Zona Waktu**: Dikunci ke **WIB (`UTC+7` / `Asia/Jakarta`)** terlepas dari zona waktu perangkat.
- **Lokasi GPS**: Diambil via `navigator.geolocation` saat Absen Masuk & Pulang, disimpan sebagai link Google Maps di kolom terpisah (`GPS Masuk` & `GPS Pulang`). `Code.gs` memulihkan `gpsIn` otomatis dari `StatusAktif` saat Absen Pulang, dan memakai `asText()` agar Google Sheets tidak mengonversi `HH:mm` / `YYYY-MM-DD` menjadi objek `Date`.
- **Sinkronisasi Pengaturan**: Perubahan di tab *Aturan & Tarif* tersimpan ke tab `Pengaturan` dan langsung memperbarui perhitungan serta UI di semua perangkat tanpa deploy ulang ke GitHub.
- **Notifikasi Hari ke-6 (On-Call)**: Tidak ada kartu/perhitungan uang makan 5 hari. Sistem memantau minggu kerja (Senin–Minggu) dan menampilkan banner oranye, toast, serta badge *On-Call ke-6* jika masuk pada hari ke-6 (1 hari libur mingguan fleksibel).
- **Urutan Riwayat**: Toggle urutan tanggal (`Terlama ↑` / `Terbaru ↓`), default terlama ke terbaru.

## 5. Status & Catatan Terakhir
- `index.html` dan `Code.gs` sudah mencakup penghapusan kartu uang makan, banner On-Call hari ke-6, periode cutoff tanggal 3–2 WIB, sinkronisasi `Pengaturan`, dan pemisahan kolom `GPS Masuk` / `GPS Pulang`.
- Setiap ada perubahan aturan bisnis atau fitur baru, perbarui juga file ini agar konteks tetap sinkron.

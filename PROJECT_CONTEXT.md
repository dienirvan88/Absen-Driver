# AbsenDriver — Konteks & Spesifikasi Project

## 1. Tujuan Project
Aplikasi web **AbsenDriver** untuk menggantikan absensi kertas manual bagi pengemudi tunggal (**Arifin**, nomor plat **B 1712 WMW**). Pengemudi mencatat kehadiran secara real-time dari HP, sementara Admin memantau riwayat, lokasi GPS, ketercapaian jam kerja, serta perhitungan lembur otomatis dalam satu dasbor tersinkronisasi.

## 2. Arsitektur & Hosting
- **Frontend (`index.html`)**: Single-file HTML/CSS/JS mandiri menggunakan Tailwind CSS `3.4.17`, Chart.js `4.4.1`, dan Google Fonts (`Inter`).
- **Hosting**: GitHub Pages — https://dienirvan88.github.io/Absen-Driver/
- **Backend & Database (`Code.gs` + Google Sheets)**: Google Apps Script Web App (`doGet` & `doPost`) dengan 3 tab otomatis:
  - `Absensi`: Riwayat shift lengkap (`id`, `driverId`, `driverName`, `plate`, `date`, `clockIn`, `clockOut`, `note`, `createdAt`, `gpsIn`, `gpsOut`).
  - `StatusAktif`: Shift yang sedang berjalan (sinkronisasi tombol Absen Pulang, durasi, catatan, dan `gpsIn` antar-perangkat; kolom A–E).
  - `Pengaturan`: Konfigurasi terpusat (`dailyStandardHours`, `monthlyTargetHours`, `monthlyOvertimeRate`, `nightOvertimeRate`, `mealAllowanceDailyRate`, `mealCycleDays`, `mealCycleStartDate`, `sixthDayMealIncentive`).

## 3. Pemisahan Akses (URL Parameter)
- **Mode Admin**: URL utama tanpa `mode=driver`. Akses penuh: koreksi manual, hapus riwayat, tambah pengemudi, ekspor CSV, tampilan nominal Rp uang makan rolling 5 hari & insentif hari ke-6, dan tab *Aturan & Tarif*.
- **Mode Pengemudi**: URL dengan `?url=<APPS_SCRIPT_URL>&mode=driver`. Menyembunyikan koreksi manual, tombol hapus, tambah pengemudi, badge tarif, teks instruksi hapus, dan tab *Aturan & Tarif*; kartu progres uang makan & banner Hari 1/5 hanya menampilkan progres hari/paket tanpa nominal Rp; tetap memiliki Absen Cepat Real-Time, Catatan/Rute, dan riwayat dengan tombol urutkan tanggal.

## 4. Aturan Bisnis & Keputusan Teknis (Final)
- **Pengemudi**: Tunggal — Arifin (`B 1712 WMW`), tanpa data dummy awal.
- **Jam Kerja Standar**: 9 jam/hari; target bulanan **198 jam reguler/bulan** (hanya jam kerja `<= 21.00 WIB`).
- **Lembur Bulanan (`> 198 jam reguler`)**: Rp 15.000/jam (prorata per menit).
- **Lembur Malam (`> 21.00 WIB`)**: Rp 15.000/jam (prorata per menit). Jam setelah 21.00 tidak masuk hitungan dan tidak memotong target 198 jam reguler.
- **Periode Cutoff & Pembayaran**: Tanggal **3 bulan berjalan s/d tanggal 2 bulan berikutnya**, dibayar setiap **tanggal 3** (mencegah double counting di tanggal 2).
- **Zona Waktu**: Dikunci ke **WIB (`UTC+7` / `Asia/Jakarta`)** terlepas dari zona waktu perangkat.
- **Lokasi GPS**: Diambil via `navigator.geolocation` saat Absen Masuk & Pulang, disimpan sebagai link Google Maps di kolom terpisah (`GPS Masuk` & `GPS Pulang`). `Code.gs` memulihkan `gpsIn` otomatis dari `StatusAktif` saat Absen Pulang, dan memakai `asText()` agar Google Sheets tidak mengonversi `HH:mm` / `YYYY-MM-DD` menjadi objek `Date`.
- **Sinkronisasi Pengaturan**: Perubahan di tab *Aturan & Tarif* (termasuk tarif makan, jumlah hari per paket, tanggal mulai siklus, dan tarif insentif hari ke-6) tersimpan ke tab `Pengaturan` dan langsung memperbarui perhitungan serta UI di semua perangkat tanpa deploy ulang ke GitHub.
- **Uang Makan Rolling 5 Hari (Senin–Jumat)**: Default **Rp 30.000/hari** dengan lump sum 5 hari = **Rp 150.000** lintas minggu. Pengurangan kuota kartu makan (`H1–H5`) **HANYA** berlaku untuk hari masuk **Senin s/d Jumat** (sejak tanggal mulai siklus jika diisi); absen pada **Weekend (Sabtu/Minggu)** dan **Hari ke-6 On-Call** tidak memotong kuota makan dan diberi badge *Weekend • Non-Kuota* / *Kuota Tidak Dipotong* beserta catatan di kartu makan agar bebas double counting. Kartu progres 5 slot (`H1–H5`) tampil di bawah kartu KPI, banner notifikasi muncul setiap masuk **Hari 1/5**, dan nominalnya **dipisahkan dari Total Benefit (Tgl 3)**. Di `mode=driver`, kartu dan banner hanya menampilkan progres hari/paket tanpa nominal Rp.
- **Insentif Uang Makan Hari ke-6 (On-Call)**: Jika masuk 6 hari dalam 1 minggu kalender (Senin–Minggu), sistem menampilkan banner oranye, toast, serta badge *On-Call ke-6* + *Kuota Tidak Dipotong*. Default insentif **Rp 30.000/kejadian**, tidak memotong kuota makan 5 hari, dan nominalnya masuk ke **Total Benefit (Tgl 3)**, tabel **Rekap**, serta ekspor **CSV**.
- **Urutan Riwayat**: Toggle urutan tanggal (`Terlama ↑` / `Terbaru ↓`), default terlama ke terbaru.

## 5. Status & Catatan Terakhir
- `index.html` sudah mencakup kartu progres Uang Makan Rolling 5 Hari (Senin–Jumat) lintas minggu dengan 5 slot (`H1–H5`), banner notifikasi Hari 1/5, perlindungan non-kuota untuk Weekend & On-Call Hari ke-6, mode driver tanpa nominal Rp pada kartu makan, tambahan Insentif Uang Makan Hari ke-6 di Total Benefit (Tgl 3), Rekap & CSV, serta sinkronisasi pengaturan makan/insentif ke tab `Pengaturan` Google Sheets.
- Pastikan `Code.gs` pada tab `Pengaturan` menyimpan seluruh kunci pengaturan termasuk `mealCycleStartDate` sebagai teks (`asText()`) agar format `YYYY-MM-DD` tidak terkonversi oleh Google Sheets.
- Setiap ada perubahan aturan bisnis atau fitur baru, perbarui juga file ini agar konteks tetap sinkron.

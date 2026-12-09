# AbsenDriver — Konteks & Spesifikasi Project

## 1. Tujuan Project
Aplikasi web **AbsenDriver** untuk menggantikan absensi kertas manual bagi pengemudi tunggal (**Arifin**, nomor plat **B 1712 WMW**). Pengemudi mencatat kehadiran secara real-time dari HP, sementara Admin memantau riwayat, lokasi GPS, ketercapaian jam kerja, serta perhitungan lembur otomatis dalam satu dasbor tersinkronisasi.

## 2. Arsitektur & Hosting
- **Frontend (`index.html`)**: Single-file HTML/CSS/JS mandiri menggunakan Tailwind CSS `3.4.17`, Chart.js `4.4.1`, dan Google Fonts (`Inter`).
- **Hosting**: GitHub Pages — https://dienirvan88.github.io/Absen-Driver/
- **Backend & Database (`Code.gs` + Google Sheets)**: Google Apps Script Web App (`doGet` & `doPost`) dengan 3 tab otomatis:
  - `Absensi`: Riwayat shift lengkap (`id`, `driverId`, `driverName`, `plate`, `date`, `clockIn`, `clockOut`, `note`, `createdAt`, `gpsIn`, `gpsOut`).
  - `StatusAktif`: Shift yang sedang berjalan (sinkronisasi tombol Absen Pulang, durasi, catatan, dan `gpsIn` antar-perangkat; kolom A–E).
  - `Pengaturan`: Konfigurasi terpusat (`dailyStandardHours`, `monthlyTargetHours`, `monthlyOvertimeRate`, `nightOvertimeRate`, `holidayOvertimeRate`, `mealAllowanceDailyRate`, `mealCycleDays`, `mealCycleStartDate`, `sixthDayMealIncentive`, `customHolidays`).

## 3. Pemisahan Akses (URL Parameter)
- **Mode Admin**: URL utama tanpa `mode=driver`. Akses penuh: koreksi manual, hapus riwayat, tambah pengemudi, ekspor CSV, tampilan nominal Rp uang makan rolling 5 hari, insentif hari ke-6, lembur hari ke-7 / tanggal merah, dan tab *Aturan & Tarif*.
- **Mode Pengemudi**: URL dengan `?url=<APPS_SCRIPT_URL>&mode=driver`. Menyembunyikan koreksi manual, tombol hapus, tambah pengemudi, badge tarif, teks instruksi hapus, dan tab *Aturan & Tarif*; kartu progres uang makan & banner (Hari 1/5, On-Call Hari ke-6, Lembur Hari Libur/Hari ke-7) hanya menampilkan status/progres tanpa nominal Rp; tetap memiliki Absen Cepat Real-Time, Catatan/Rute, dan riwayat dengan tombol urutkan tanggal.

## 4. Aturan Bisnis & Keputusan Teknis (Final)
- **Pengemudi**: Tunggal — Arifin (`B 1712 WMW`), tanpa data dummy awal.
- **Jam Kerja Standar**: 9 jam/hari; target bulanan **198 jam reguler/bulan** (hanya jam kerja `<= 21.00 WIB` di luar Hari ke-7 dan Tanggal Merah).
- **Lembur Bulanan (`> 198 jam reguler`)**: Rp 15.000/jam (prorata per menit).
- **Lembur Malam (`> 21.00 WIB`)**: Rp 15.000/jam (prorata per menit) pada hari kerja normal. Jam setelah 21.00 tidak masuk hitungan dan tidak memotong target 198 jam reguler.
- **Lembur Hari ke-7 (Full 1 Minggu) & Tanggal Merah Indonesia**: Jika pengemudi masuk full 7 hari dalam 1 minggu kalender (Senin–Minggu, yakni hari ke-7) dan/atau masuk pada Tanggal Merah Nasional Indonesia (daftar resmi SKB 3 Menteri 2025–2027 bawaan + opsi `customHolidays`), seluruh jam kerja pada hari tersebut dihitung lembur hari libur sebesar **Rp 25.000/jam** (prorata per menit, dapat diatur di tab *Aturan & Tarif*). Jam tersebut tidak masuk target 198 jam dan tidak dihitung ganda dengan lembur malam Rp 15.000/jam; masuk ke **Total Benefit (Tgl 3)**, tabel **Rekap**, grafik, dan ekspor **CSV**.
- **Periode Cutoff & Pembayaran**: Tanggal **3 bulan berjalan s/d tanggal 2 bulan berikutnya**, dibayar setiap **tanggal 3** (mencegah double counting di tanggal 2).
- **Zona Waktu**: Dikunci ke **WIB (`UTC+7` / `Asia/Jakarta`)** terlepas dari zona waktu perangkat.
- **Lokasi GPS**: Diambil via `navigator.geolocation` saat Absen Masuk & Pulang, disimpan sebagai link Google Maps di kolom terpisah (`GPS Masuk` & `GPS Pulang`). `Code.gs` memulihkan `gpsIn` otomatis dari `StatusAktif` saat Absen Pulang, dan memakai `asText()` agar Google Sheets tidak mengonversi `HH:mm` / `YYYY-MM-DD` menjadi objek `Date`.
- **Sinkronisasi Pengaturan**: Perubahan di tab *Aturan & Tarif* (termasuk tarif makan, jumlah hari per paket, tanggal mulai siklus, tarif insentif hari ke-6, tarif lembur hari libur/H7, dan tanggal merah tambahan) tersimpan ke tab `Pengaturan` dan langsung memperbarui perhitungan serta UI di semua perangkat tanpa deploy ulang ke GitHub.
- **Uang Makan Rolling 5 Hari**: Default **Rp 30.000/hari** dengan lump sum 5 hari = **Rp 150.000** lintas minggu, dengan default tanggal mulai siklus **`2026-12-07`** (sehingga absen 7 Des 2026 = `H1/5 • P1`, 8 Des 2026 = `H2/5 • P1`, sesuai realisasi pembayaran di lapangan; dapat diubah di tab *Aturan & Tarif*). Pengurangan kuota kartu makan (`H1–H5`) berlaku untuk **5 hari kerja pertama dalam 1 minggu kalender (Senin–Minggu)** mulai `mealCycleStartDate`, **termasuk absen di Weekend (Sabtu/Minggu) apabila total hari kerja pada minggu itu belum mencapai 6 hari** (1 hari unik = 1 slot). **Hari ke-6 (On-Call)** dan **Hari ke-7 (Full Minggu)** tidak memotong kuota makan dan diberi badge *Kuota Tidak Dipotong* beserta catatan di kartu makan agar bebas double counting. Kartu progres 5 slot (`H1–H5`) tampil di bawah kartu KPI, banner notifikasi muncul setiap masuk **Hari 1/5**, dan nominalnya **dipisahkan dari Total Benefit (Tgl 3)**. Di `mode=driver`, kartu dan banner hanya menampilkan progres hari/paket tanpa nominal Rp.
- **Insentif Uang Makan Hari ke-6 (On-Call)**: Jika masuk 6 hari dalam 1 minggu kalender (Senin–Minggu), pada hari ke-6 pengemudi berhak mendapat insentif tambahan makan default **Rp 30.000/kejadian** tanpa memotong kuota makan 5 hari, ditampilkan dengan banner oranye, toast, badge *On-Call ke-6* + *Kuota Tidak Dipotong*, serta masuk ke **Total Benefit (Tgl 3)**, tabel **Rekap**, dan ekspor **CSV**.
- **Urutan Riwayat**: Toggle urutan tanggal (`Terlama ↑` / `Terbaru ↓`), default terlama ke terbaru.

## 5. Status & Catatan Terakhir
- `index.html` sudah mencakup aturan lengkap: Uang Makan Rolling 5 Hari dengan default mulai siklus `2026-12-07` (termasuk Weekend saat < 6 hari kerja/minggu memotong kuota), Insentif Uang Makan Hari ke-6 tanpa potong kuota, Lembur Hari ke-7 (full 7 hari seminggu) & Tanggal Merah Nasional RI (SKB 3 Menteri 2025–2027 + custom) Rp 25.000/jam, pemisahan nominal uang makan rolling dari Total Benefit (Tgl 3), mode driver tanpa nominal Rp pada kartu/banner, serta sinkronisasi seluruh pengaturan ke tab `Pengaturan` Google Sheets.
- Pastikan `Code.gs` pada tab `Pengaturan` menyimpan kunci teks (`mealCycleStartDate`, `customHolidays`) dengan `asText()` agar format tanggal tidak terkonversi oleh Google Sheets.
- Setiap ada perubahan aturan bisnis atau fitur baru, perbarui juga file ini agar konteks tetap sinkron.

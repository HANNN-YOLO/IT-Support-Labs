# Hasil Pengujian — Printer Installation & Print Queue Management

**Lab:** Hardware Troubleshooting / Printer Support  
**Lingkungan:** Windows 11 Pro Virtual Machine  
**Printer:** Microsoft Print to PDF  
**Virtualisasi:** Oracle VirtualBox

## 1. Tujuan Pengujian

Memverifikasi bahwa Windows dapat memproses dokumen melalui alur
pencetakan virtual dan menghasilkan file PDF yang dapat dibaca.

## 2. Prosedur Pengujian

1. Membuka Windows Settings.
2. Memilih Bluetooth & devices → Printers & scanners.
3. Memastikan Microsoft Print to PDF tersedia.
4. Membuka Printer Properties untuk memeriksa konfigurasi printer.
5. Membuka print queue untuk memantau aktivitas print job.
6. Mengirim dokumen untuk pengujian.
7. Memeriksa status print job.
8. Membuka file PDF yang dihasilkan untuk memverifikasi hasil.

## 3. Hasil Pengujian

| Item Pengujian       | Hasil yang Diharapkan           | Hasil Aktual                 | Status   |
| -------------------- | ------------------------------- | ---------------------------- | -------- |
| Deteksi printer      | Microsoft Print to PDF tersedia | Printer terdeteksi           | Berhasil |
| Konfigurasi printer  | Printer Properties dapat dibuka | Jendela konfigurasi terbuka  | Berhasil |
| Print queue          | Antrean cetak dapat diakses     | Print queue berhasil dibuka  | Berhasil |
| Pemrosesan print job | Dokumen diproses                | Status menunjukkan `Printed` | Berhasil |
| Pembuatan PDF        | File PDF berhasil dibuat        | File PDF dihasilkan          | Berhasil |
| Verifikasi output    | PDF dapat dibuka dan dibaca     | PDF berhasil dibuka          | Berhasil |

## 4. Resolution

Dokumen berhasil diproses menggunakan Microsoft Print to PDF.

Tidak ditemukan kesalahan pencetakan selama pengujian. Print job
berhasil diselesaikan dan file PDF yang dihasilkan dapat diakses.

## 5. Verification

Pengujian dinyatakan berhasil berdasarkan hasil berikut:

- Microsoft Print to PDF tersedia di Windows.
- Printer Properties dapat diakses.
- Print queue menampilkan print job yang telah selesai.
- Status pekerjaan cetak menunjukkan `Printed`.
- File PDF yang dihasilkan dapat dibuka dan dibaca.

## 6. Evidence

Screenshot pendukung tersedia di dalam direktori `Evidence/`.

- Pemeriksaan printer yang terdeteksi.
- Pemeriksaan konfigurasi printer.
- Status print queue.
- Pengiriman dokumen dan verifikasi hasil.

## 7. Lessons Learned

- Pengelolaan printer di Windows dapat dilakukan melalui Settings.
- Printer Properties menyediakan akses ke konfigurasi printer.
- Print Queue digunakan untuk memantau status print job.
- Print job virtual yang berhasil menunjukkan bahwa alur pencetakan
  virtual Windows berfungsi.
- Microsoft Print to PDF tidak menguji mekanisme printer fisik,
  paper handling, tinta, toner, maupun fungsi scanner.

## 8. Kesimpulan

Pengujian pencetakan virtual berhasil diselesaikan.

Lab ini menunjukkan praktik dasar pengelolaan printer Windows dan
verifikasi print job. Praktik troubleshooting printer fisik lebih
lanjut membutuhkan akses ke printer nyata atau lingkungan pelatihan
hardware yang sesuai.

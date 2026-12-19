# Printer Installation & Print Queue Management

**Kategori:** Hardware Troubleshooting / Printer Support  
**Lingkungan Lab:** Windows 11 Pro Virtual Machine  
**Virtualisasi:** Oracle VirtualBox  
**Printer:** Microsoft Print to PDF

## Gambaran Umum

Lab ini berfokus pada pengelolaan printer dasar dan verifikasi print job
di lingkungan Windows 11 Pro virtual.

Tujuan praktik ini adalah memahami cara:

- Mengidentifikasi printer yang tersedia di Windows.
- Memeriksa konfigurasi printer melalui Printer Properties.
- Membuka dan memantau print queue.
- Mengirim dokumen sebagai print job.
- Memverifikasi status print job dan hasil yang dihasilkan.

## Lingkungan Lab

| Komponen     | Konfigurasi                                  |
| ------------ | -------------------------------------------- |
| Host OS      | Windows 11                                   |
| Virtualisasi | Oracle VirtualBox 7.2.22                     |
| Guest OS     | Windows 11 Pro 64-bit                        |
| Printer      | Microsoft Print to PDF                       |
| Tools        | Windows Settings, File Explorer, Print Queue |
| Penyimpanan  | Folder IT Support Labs di drive I:           |

## Ruang Lingkup Lab

Lab ini mencakup alur pencetakan Windows menggunakan Microsoft Print to PDF.

Lab ini tidak mensimulasikan mekanisme printer fisik, seperti:

- Paper jam dan masalah paper feed.
- Roller, cartridge, tinta, atau toner.
- Konektivitas printer fisik.
- Fungsi scanner dan Automatic Document Feeder (ADF).

## Struktur Folder

```text
printer-installation-print-queue-management/
├── Evidence/
│   ├── Checking the list of detected printers.png
│   ├── Checking the printer configuration.png
│   ├── Opening the print queue.png
│   └── Sending documents for testing.png
├── Result/
│   ├── Printer Installation & Print Queue Management - EN.pdf
│   ├── Printer Installation & Print Queue Management - ID.pdf
│   ├── test-print-result-EN.md
│   └── test-print-result-ID.md
├── printer-installation-print-queue.png
├── README.md
└── Readme-id.md
```

## Alur Praktik

1. Memeriksa daftar printer yang terdeteksi.
2. Memeriksa konfigurasi printer.
3. Membuka print queue.
4. Mengirim dokumen untuk pengujian.
5. Memverifikasi status print job.
6. Memastikan file PDF yang dihasilkan dapat dibuka.

## Hasil

Print job virtual berhasil diproses menggunakan Microsoft Print to PDF.

Print queue menunjukkan status Printed, dan file PDF yang dihasilkan
berhasil dibuka serta diverifikasi.

## Dokumentasi

## Documentation

- [English Lab Documentation (PDF)](./Result/Printer%20Installation%20%26%20Print%20Queue%20Management%20-%20EN.pdf)
- [Indonesian Lab Documentation (PDF)](./Result/Printer%20Installation%20%26%20Print%20Queue%20Management%20-%20ID.pdf)
- [English Test Result](./Result/test-print-result-EN.md)
- [Indonesian Test Result](./Result/test-print-result-ID.md)
- [Evidence Screenshots](./Evidence/)

## Hasil Pembelajaran

- Pengelolaan printer dasar di Windows.
- Memahami Printer Properties dan Print Queue.
- Pengiriman print job dan verifikasi hasil.
- Memahami batasan pengujian menggunakan printer virtual.

## Batasan

Praktik ini menggunakan printer virtual. Keberhasilan praktik hanya
memastikan alur pencetakan virtual Windows, bukan fungsi printer fisik.

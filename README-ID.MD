# IT Support Home Lab

Repositori pembelajaran IT Support yang berfokus pada praktik troubleshooting, administrasi sistem, dan dokumentasi dukungan teknis.

## Tentang Proyek

Repositori ini mendokumentasikan perjalanan pembelajaran mandiri saya di bidang IT Support melalui praktik lab, latihan troubleshooting, dan dokumentasi teknis.

Tujuan proyek ini adalah mengembangkan keterampilan praktis dalam mendiagnosis, melakukan troubleshooting, dan menyelesaikan permasalahan IT umum di lingkungan lab yang terkontrol.

Setiap lab berisi langkah praktik, bukti kegiatan, hasil pengujian, serta dokumentasi dalam Bahasa Inggris dan Bahasa Indonesia.

## Area Pembelajaran

Repositori ini disusun berdasarkan enam area utama IT Support:

| No. | Area Pembelajaran            | Status            |
| --- | ---------------------------- | ----------------- |
| 1   | Hardware Troubleshooting     | Selesai           |
| 2   | Software Troubleshooting     | Direncanakan      |
| 3   | Network Troubleshooting      | Sedang Dikerjakan |
| 4   | User Account Management      | Direncanakan      |
| 5   | Helpdesk & Technical Support | Direncanakan      |
| 6   | Maintenance & Documentation  | Direncanakan      |

## Dokumentasi Lab

### 1. Hardware Troubleshooting

**Lab: Printer Installation & Print Queue Management**

Lab ini berfokus pada pengelolaan printer dasar dan verifikasi print job menggunakan Microsoft Print to PDF pada lingkungan virtual Windows 11 Pro.

Materi praktik:

- Deteksi printer
- Pemeriksaan konfigurasi printer
- Pengelolaan print queue
- Pengiriman print job
- Verifikasi hasil

[Lihat Dokumentasi Lab](1.%20Hardware%20Troubleshooting/printer-installation-print-queue-management/README.md)

### 3. Network Troubleshooting

**Lab Saat Ini: Network Configuration and Troubleshooting with DNS and DHCP Server**

Lab ini berfokus pada konfigurasi dan troubleshooting layanan jaringan di lingkungan VirtualBox menggunakan Windows Server 2025 dan Windows 11 Pro Client. Lab menggunakan jaringan Host-only untuk komunikasi privat server-client, sedangkan adapter NAT terpisah digunakan untuk akses internet.

Materi praktik:

- Konfigurasi adapter jaringan Server dan Client
- Konfigurasi IPv4 statis pada adapter Host-only Server
- Konfigurasi DHCP Scope dan pemberian alamat IPv4 otomatis kepada Client
- Verifikasi DHCP Address Lease
- Konfigurasi DNS Server dengan Forward Lookup Zone dan Reverse Lookup Zone
- Pemeriksaan konfigurasi DNS Client dan pengujian resolusi nama
- Pengujian konektivitas Client-to-Server dan Server-to-Client
- Troubleshooting Firewall dan DNS menggunakan tools bawaan Windows

[Lihat Dokumentasi Lab](3.%20Network%20Troubleshooting/network-configuration-%26-troubleshooting-with-DNS-%26-DHCP-Server/README.md)

**Catatan lab:** Resolusi nama DNS bergantung pada record DNS yang dikonfigurasi atau didaftarkan pada zone. DNS Server yang merespons query tidak berarti setiap host sudah memiliki record A atau PTR. Temuan troubleshooting dan hasil pengujian aktual dicatat pada file Result lab.

## Lingkungan Lab

| Komponen        | Deskripsi                                                                                    |
| --------------- | -------------------------------------------------------------------------------------------- |
| Host OS         | Windows 11                                                                                   |
| Virtualisasi    | Oracle VirtualBox                                                                            |
| Virtual Machine | Windows 11 Pro Client, Windows Server 2025                                                   |
| Jaringan        | NAT dan Host-only                                                                            |
| Dokumentasi     | Markdown dan PDF                                                                             |
| Tools           | Windows Settings, Server Manager, DHCP, DNS Manager, PowerShell, dan utilitas bawaan Windows |

## Struktur Repositori

```text
Labs IT Support/
├── 1. Hardware Troubleshooting/
│   └── printer-installation-print-queue-management/
        ├── Evidence/
│       ├── Result/
│       ├── README.md
│       └── README-ID.md
├── 2. Software Troubleshooting/
├── 3. Network Troubleshooting/
│   └── network-configuration-&-troubleshooting-with-DNS-&-DHCP-Server/
│       ├── Evidence/
│       ├── Result/
│       ├── README.md
│       └── README-ID.md
├── 4. User Account Management/
├── 5. Helpdesk Technical Support/
├── 6. Maintenance Documentation/
├── README.md
└── README-ID.MD
```

## Format Dokumentasi

Setiap lab dapat berisi:

- `README.md` — Gambaran umum dan dokumentasi lab dalam Bahasa Inggris
- `README-ID.md` — Gambaran umum dan dokumentasi lab dalam Bahasa Indonesia
- `Evidence/` — Screenshot kegiatan praktik dan pengujian
- `Result/` — Hasil pengujian dan laporan detail, umumnya dalam Markdown dan PDF

## Disclaimer

Repositori ini dibuat untuk pembelajaran mandiri dan pengembangan keterampilan.

Praktik dilakukan dalam lingkungan yang terkontrol. Beberapa latihan menggunakan sistem virtual dan belum tentu sepenuhnya merepresentasikan hardware fisik atau lingkungan IT produksi.

## Author

IT Support Self-Learning Project

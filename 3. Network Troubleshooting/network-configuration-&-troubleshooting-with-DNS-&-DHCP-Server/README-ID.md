# Network Configuration and Troubleshooting with DNS and DHCP Server

**Kategori:** Network Troubleshooting / DNS & DHCP

## Gambaran Umum

Lab virtual menggunakan Windows Server 2025 sebagai DHCP/DNS Server dan Windows 11 Pro sebagai client. Lab memeriksa pemberian IP, konektivitas Host-only, konfigurasi DNS, serta troubleshooting dasar.

## Tujuan

- Mengonfigurasi adapter NAT dan Host-only di VirtualBox.
- Menetapkan IPv4 statis pada adapter Host-only server.
- Mengonfigurasi DHCP Scope dan memverifikasi client lease.
- Mengatur DNS internal dan DNS suffix melalui DHCP Scope Options.
- Menguji konektivitas dan perilaku DNS dengan `ipconfig`, `ping`, dan `nslookup`.

## Lingkungan

| Komponen              | Konfigurasi                             |
| --------------------- | --------------------------------------- |
| Hypervisor            | Oracle VirtualBox                       |
| Server                | Windows Server 2025                     |
| Client                | Windows 11 Pro                          |
| Subnet Host-only      | `192.168.133.0/24`                      |
| IPv4 Host-only Server | `192.168.133.10/24` (statis)            |
| IPv4 Host-only Client | `192.168.133.11/24` (teramati via DHCP) |
| DHCP / DNS internal   | `192.168.133.10`                        |
| DHCP DNS suffix       | `lab.test`                              |
| Adapter jaringan      | NAT dan Host-only                       |

NAT digunakan untuk konektivitas eksternal jika diperlukan. Host-only adalah jaringan lab terisolasi. DNS yang terlihat pada adapter NAT berbeda dari konfigurasi DNS internal Host-only.

## Ruang Lingkup

Pengalamatan IPv4 dan adapter; DHCP role, scope, options, dan leases; DNS zone dan record; ICMPv4 dan Windows Firewall; tools troubleshooting jaringan.

## Struktur Repository

```text
Project/
├── Evidence/
│   ├── Set Up DHCP Server/
│   ├── Set up DNS Server/
│   └── screenshot pengujian jaringan
├── Result/
│   ├── Network Configuration and Troubleshooting with DNS and DHCP Server - EN.pdf
│   ├── Network Configuration and Troubleshooting with DNS and DHCP Server - ID.pdf
│   ├── Network Configuration and Troubleshooting with DNS and DHCP Server - EN.md
│   └── Network Configuration and Troubleshooting with DNS and DHCP Server - ID.md
├── README.md
└── README-ID.md
```

## Alur

1. Mengatur adapter VirtualBox.
2. Menetapkan IP statis Host-only server.
3. Menginstal dan mengonfigurasi DHCP Server beserta scope.
4. Mengatur opsi DNS Server dan DNS suffix pada DHCP.
5. Mengonfigurasi DNS zone/record sesuai skenario.
6. Memeriksa konfigurasi IP client dan DHCP lease.
7. Menguji konektivitas server-client dan query DNS.
8. Mendokumentasikan hasil dan evidence.

## Hasil

Client memperoleh IPv4 Host-only melalui DHCP dan konfigurasi/lease diperiksa. Konektivitas IP serta perilaku query DNS diuji. Resolusi nama DNS bergantung pada ketersediaan record yang cocok dan client mengarah ke DNS Server yang tepat.

## Dokumentasi

- [Laporan PDF Bahasa Inggris](./Result/Network%20Configuration%20and%20Troubleshooting%20with%20DNS%20and%20DHCP%20Server%20-%20EN.pdf)
- [Laporan PDF Bahasa Indonesia](./Result/Network%20Configuration%20and%20Troubleshooting%20with%20DNS%20and%20DHCP%20Server%20-%20ID.pdf)
- [Ringkasan hasil Bahasa Inggris](./Result/Network%20Configuration%20and%20Troubleshooting%20with%20DNS%20and%20DHCP%20Server%20-%20EN.md)
- [Ringkasan hasil Bahasa Indonesia](./Result/Network%20Configuration%20and%20Troubleshooting%20with%20DNS%20and%20DHCP%20Server%20-%20ID.md)
- [Folder Evidence](./Evidence/)

## Tools

Windows Server Manager, DHCP Console, DNS Manager, PowerShell/Command Prompt, Oracle VirtualBox.

## Batasan

Lab ini menggunakan jaringan Host-only virtual, bukan LAN fisik. Resolusi DNS hanya berhasil jika record yang sesuai tersedia. Adapter NAT dan Host-only memiliki pengaturan terpisah.

## Hasil Pembelajaran

Memahami IP statis server dan DHCP lease; membedakan NAT dan Host-only; memeriksa DNS zone/record serta output `nslookup`; melakukan troubleshooting bertahap pada adapter, IP, DHCP, DNS, dan firewall.

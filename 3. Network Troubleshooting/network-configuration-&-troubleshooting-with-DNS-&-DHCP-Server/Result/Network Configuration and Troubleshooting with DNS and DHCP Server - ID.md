# Ringkasan Hasil Lab — Network Configuration and Troubleshooting with DNS and DHCP Server

**Kategori:** Network Troubleshooting / DNS & DHCP

## Ringkasan

Lab menggunakan VirtualBox dengan Windows Server 2025 dan Windows 11 Pro Client. NAT mendukung akses eksternal jika diperlukan, sedangkan Host-only menyediakan jaringan internal lab yang terisolasi.

## Ringkasan Konfigurasi

- Subnet Host-only: `192.168.133.0/24`
- IP Host-only Server: `192.168.133.10/24` (statis)
- IP Host-only Client: `192.168.133.11/24` (lease DHCP yang teramati)
- DHCP Server dan DNS internal: `192.168.133.10`
- DHCP DNS suffix: `lab.test`

## Verifikasi

- Memeriksa konfigurasi client dengan `ipconfig /all`.
- Memperbarui dan memverifikasi DHCP lease.
- Menguji konektivitas IP client-server menggunakan `ping`.
- Memeriksa perilaku query DNS menggunakan `nslookup`.

## Interpretasi DNS

Label `Unknown` yang ditampilkan untuk DNS Server pada `nslookup` umumnya menunjukkan reverse PTR record yang mengidentifikasi IP DNS Server belum tersedia. Hal ini tidak otomatis membuktikan layanan DNS bermasalah. Resolusi nama forward memerlukan record DNS yang cocok pada zone yang ditanyakan.

## Hasil

Pemberian IP client melalui DHCP dan konfigurasi Host-only diperlihatkan. Konektivitas dan perilaku DNS diperiksa. Hasil DNS didokumentasikan berdasarkan record serta respons yang benar-benar diamati, bukan asumsi bahwa semua record otomatis dibuat.

## Evidence

Screenshot diorganisasi dalam folder `Evidence/` project. Prosedur dan temuan detail terdapat pada laporan PDF pendamping.

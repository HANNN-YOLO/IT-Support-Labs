# Lab Result Summary — Network Configuration and Troubleshooting with DNS and DHCP Server

**Category:** Network Troubleshooting / DNS & DHCP

## Summary

The lab used VirtualBox with Windows Server 2025 and Windows 11 Pro Client. NAT supported external access when needed, while Host-only provided the isolated internal lab network.

## Configuration Snapshot

- Host-only subnet: `192.168.133.0/24`
- Server Host-only IP: `192.168.133.10/24` (static)
- Client Host-only IP: `192.168.133.11/24` (observed DHCP lease)
- DHCP Server and internal DNS: `192.168.133.10`
- DHCP DNS suffix: `lab.test`

## Verification

- Inspected client configuration using `ipconfig /all`.
- Renewed/verified the DHCP lease.
- Tested client-server IP connectivity using `ping`.
- Inspected DNS query behavior using `nslookup`.

## DNS Interpretation

The `Unknown` label shown for a DNS server in `nslookup` commonly indicates that a reverse PTR record identifying that DNS server IP is unavailable. It does not, by itself, prove that DNS service is malfunctioning. Forward name resolution requires a matching DNS record in the queried zone.

## Outcome

DHCP-based client addressing and Host-only configuration were demonstrated. Connectivity and DNS behavior were examined. Report DNS results according to the records and responses actually observed, not an assumption that all records are automatically created.

## Evidence

Screenshots are organized in the project `Evidence/` folder. Detailed procedures and findings are provided in the accompanying PDF report.

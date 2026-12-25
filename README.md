# IT Support Home Lab

A practical IT Support learning repository focused on hands-on troubleshooting, system administration, and technical support documentation.

## About This Project

This repository documents my self-learning journey in IT Support through practical labs, troubleshooting exercises, and technical documentation.

The goal is to develop practical skills in diagnosing, troubleshooting, and resolving common IT issues in a controlled lab environment.

Each lab includes practical steps, supporting evidence, test results, and documentation in English and Indonesian.

## Learning Areas

The repository is organized into six core IT Support areas:

| No. | Learning Area                | Status      |
| --- | ---------------------------- | ----------- |
| 1   | Hardware Troubleshooting     | Completed   |
| 2   | Software Troubleshooting     | Planned     |
| 3   | Network Troubleshooting      | In Progress |
| 4   | User Account Management      | Planned     |
| 5   | Helpdesk & Technical Support | Planned     |
| 6   | Maintenance & Documentation  | Planned     |

## Lab Documentation

### 1. Hardware Troubleshooting

**Lab: Printer Installation & Print Queue Management**

This lab focuses on basic printer management and print job verification using Microsoft Print to PDF in a Windows 11 Pro virtual environment.

Topics covered:

- Printer detection
- Printer configuration inspection
- Print queue management
- Print job submission
- Output verification

[View Lab Documentation](1.%20Hardware%20Troubleshooting/printer-installation-print-queue-management/README.md)

### 3. Network Troubleshooting

**Current Lab: Network Configuration and Troubleshooting with DNS and DHCP Server**

This lab focuses on configuring and troubleshooting network services in a VirtualBox environment using Windows Server 2025 and a Windows 11 Pro client. The lab uses a Host-only network for private server-client communication, while a separate NAT adapter provides internet access.

Topics covered:

- Server and client network adapter configuration
- Static IPv4 configuration on the server Host-only adapter
- DHCP scope configuration and automatic client IPv4 assignment
- DHCP address lease verification
- DNS Server configuration with forward and reverse lookup zones
- DNS client settings and name-resolution testing
- Server-to-client and client-to-server connectivity testing
- Firewall and DNS troubleshooting using built-in Windows tools

[View Lab Documentation](3.%20Network%20Troubleshooting/network-configuration-%26-troubleshooting-with-DNS-%26-DHCP-Server/README.md)

**Lab note:** DNS name resolution depends on the DNS records configured or registered in the zone. A DNS server responding to queries does not necessarily mean that every host has a corresponding A or PTR record. Troubleshooting findings and actual test results are documented in the lab's Result files.

## Lab Environment

| Component        | Description                                                                                     |
| ---------------- | ----------------------------------------------------------------------------------------------- |
| Host OS          | Windows 11                                                                                      |
| Virtualization   | Oracle VirtualBox                                                                               |
| Virtual Machines | Windows 11 Pro Client, Windows Server 2025                                                      |
| Network          | NAT and Host-only networking                                                                    |
| Documentation    | Markdown and PDF                                                                                |
| Tools            | Windows Settings, Server Manager, DHCP, DNS Manager, PowerShell, and built-in Windows utilities |

## Repository Structure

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

## Documentation Format

Each lab may contain:

- `README.md` — Lab overview and documentation in English
- `README-ID.md` — Indonesian lab overview and documentation
- `Evidence/` — Screenshots of practical activities and tests
- `Result/` — Detailed test results and reports, commonly in Markdown and PDF

## Disclaimer

This repository is intended for personal learning and skill development.

The labs are conducted in a controlled environment. Some exercises use virtual systems and may not fully represent physical hardware or production IT environments.

## Author

IT Support Self-Learning Project

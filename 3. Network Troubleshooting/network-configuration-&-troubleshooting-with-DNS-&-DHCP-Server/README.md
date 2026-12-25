# Network Configuration and Troubleshooting with DNS and DHCP Server

**Category:** Network Troubleshooting / DNS & DHCP

## Overview

A practical virtual lab using Windows Server 2025 as DHCP/DNS server and Windows 11 Pro as client. The lab examines IP assignment, Host-only connectivity, DNS configuration, and basic troubleshooting.

## Objectives

- Configure NAT and Host-only adapters in VirtualBox.
- Set a static IPv4 address on the Server Host-only adapter.
- Configure DHCP scope and verify the client lease.
- Set the internal DNS server and DNS suffix through DHCP scope options.
- Test connectivity and DNS behavior using `ipconfig`, `ping`, and `nslookup`.

## Environment

| Component             | Configuration                           |
| --------------------- | --------------------------------------- |
| Hypervisor            | Oracle VirtualBox                       |
| Server                | Windows Server 2025                     |
| Client                | Windows 11 Pro                          |
| Host-only subnet      | `192.168.133.0/24`                      |
| Server Host-only IPv4 | `192.168.133.10/24` (static)            |
| Client Host-only IPv4 | `192.168.133.11/24` (observed via DHCP) |
| DHCP / internal DNS   | `192.168.133.10`                        |
| DHCP DNS suffix       | `lab.test`                              |
| Network adapters      | NAT and Host-only                       |

NAT is used for external connectivity when required. Host-only is the isolated lab network. DNS settings shown on the NAT adapter are distinct from the internal DNS configuration on Host-only.

## Scope

IPv4 and adapter configuration; DHCP role, scope, options and leases; DNS zones and records; ICMPv4 and Windows Firewall; network troubleshooting tools.

## Repository Structure

```text
Project/
├── Evidence/
│   ├── Set Up DHCP Server/
│   ├── Set up DNS Server/
│   └── network test screenshots
├── Result/
│   ├── Network Configuration and Troubleshooting with DNS and DHCP Server - EN.pdf
│   ├── Network Configuration and Troubleshooting with DNS and DHCP Server - ID.pdf
│   ├── Network Configuration and Troubleshooting with DNS and DHCP Server - EN.md
│   └── Network Configuration and Troubleshooting with DNS and DHCP Server - ID.md
├── README.md
└── README-ID.md
```

## Workflow

1. Configure VirtualBox adapters.
2. Set the server's Host-only static IP.
3. Install and configure DHCP Server and its scope.
4. Configure DHCP DNS Server and DNS suffix options.
5. Configure DNS zones/records for the scenario.
6. Inspect client IP configuration and DHCP lease.
7. Test server-client connectivity and DNS queries.
8. Document results and evidence.

## Results

The client obtained a Host-only IPv4 address through DHCP and its lease/configuration was inspected. IP connectivity and DNS query behavior were tested. DNS name resolution depends on matching records being present and on the client querying the intended DNS server.

## Documentation

- [English PDF report](./Result/Network%20Configuration%20and%20Troubleshooting%20with%20DNS%20and%20DHCP%20Server%20-%20EN.pdf)
- [Indonesian PDF report](./Result/Network%20Configuration%20and%20Troubleshooting%20with%20DNS%20and%20DHCP%20Server%20-%20ID.pdf)
- [English result summary](./Result/Network%20Configuration%20and%20Troubleshooting%20with%20DNS%20and%20DHCP%20Server%20-%20EN.md)
- [Indonesian result summary](./Result/Network%20Configuration%20and%20Troubleshooting%20with%20DNS%20and%20DHCP%20Server%20-%20ID.md)
- [Evidence folder](./Evidence/)

## Tools

Windows Server Manager, DHCP Console, DNS Manager, PowerShell/Command Prompt, Oracle VirtualBox.

## Limitations

This is a virtual Host-only lab rather than a physical LAN. DNS resolution only succeeds for names with appropriate records. NAT and Host-only adapters have separate settings.

## Learning Outcomes

Understand static server addressing and DHCP leases; distinguish NAT from Host-only communication; inspect DNS zones/records and interpret `nslookup`; troubleshoot progressively across adapters, IP, DHCP, DNS, and firewall.

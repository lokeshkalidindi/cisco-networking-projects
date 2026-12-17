<h1 align="center">Cisco Networking Projects</h1>

<p align="center">
  A structured collection of hands-on networking labs built in <b>Cisco Packet Tracer</b>, progressing from basic switch setup to a secure multi-site enterprise network.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white" />
  <img src="https://img.shields.io/badge/Projects-16-blue" />
  <img src="https://img.shields.io/badge/Level-Beginner%20→%20Advanced-success" />
</p>

---

## About

This repository documents my practical networking work. Each project is a complete lab that includes:

- 📁 **Packet Tracer file** (`.pkt`) — open and test the working network
- 📝 **README** — objective, topology, addressing table, configuration and verification
- ⚙️ **Configs** — running configuration of every device
- 🖼️ **Screenshots** — topology and proof of verification

Projects are ordered from **fundamentals to advanced**, so each one builds on the previous.

## Projects

| # | Project | Level | Status |
|---|---------|-------|--------|
| 01 | [Basic Switch Configuration & LAN Setup](./01-basic-switch-configuration) | Beginner | ✅ |
| 02 | [IP Subnetting & VLSM Design](./02-subnetting-vlsm) | Beginner | ⬜ |
| 03 | [Static & Default Routing](./03-static-default-routing) | Beginner | ⬜ |
| 04 | [VLANs & 802.1Q Trunking](./04-vlans-trunking) | Beginner | ⬜ |
| 05 | [Inter-VLAN Routing (Router-on-a-Stick & Layer 3 Switch)](./05-inter-vlan-routing) | Intermediate | ⬜ |
| 06 | [DHCP, DHCP Relay & DNS Server](./06-dhcp-dns-services) | Intermediate | ⬜ |
| 07 | [OSPF Single-Area & Multi-Area Routing](./07-ospf-routing) | Intermediate | ⬜ |
| 08 | [Spanning Tree & EtherChannel](./08-stp-etherchannel) | Intermediate | ⬜ |
| 09 | [Standard & Extended ACLs](./09-access-control-lists) | Intermediate | ⬜ |
| 10 | [NAT & PAT Internet Access](./10-nat-pat) | Intermediate | ⬜ |
| 11 | [Network Device Hardening](./11-device-hardening) | Intermediate | ⬜ |
| 12 | [HSRP First-Hop Redundancy](./12-hsrp) | Advanced | ⬜ |
| 13 | [Wireless LAN with Guest Isolation](./13-wireless-network) | Advanced | ⬜ |
| 14 | [Site-to-Site IPsec VPN](./14-site-to-site-vpn) | Advanced | ⬜ |
| 15 | [Network Monitoring: Syslog, SNMP & NTP](./15-network-monitoring) | Advanced | ⬜ |
| 16 | [Capstone: Secure Enterprise Network](./16-capstone-enterprise-network) | Advanced | ⬜ |

Status: ⬜ Planned · 🟨 In progress · ✅ Completed

## Skills Covered

`Switching` `VLANs` `Trunking` `Subnetting / VLSM` `Static Routing` `OSPF` `Inter-VLAN Routing` `DHCP` `DNS` `STP / RSTP` `EtherChannel` `ACLs` `NAT / PAT` `SSH` `Port Security` `DHCP Snooping` `DAI` `HSRP` `Wireless` `IPsec VPN` `Syslog` `SNMP` `NTP` `Troubleshooting`

## Tools

- Cisco Packet Tracer 8.x
- Cisco IOS CLI

## Repository Structure

```
cisco-networking-projects/
├── README.md
├── 01-basic-switch-configuration/
│   ├── README.md
│   ├── basic-switch-configuration.pkt
│   ├── configs/
│   │   ├── SW1.txt
│   │   └── ...
│   └── screenshots/
│       ├── topology.png
│       └── verification.png
├── 02-subnetting-vlsm/
└── ...
```

## How to Use

1. Clone the repo: `git clone https://github.com/lokeshkalidindi/cisco-networking-projects.git`
2. Open any `.pkt` file in Cisco Packet Tracer.
3. Follow that project's README to see what was configured and how it was verified.

## Author

**Lokesh Kalidindi** — M.Tech Cybersecurity & Digital Forensics, VIT Bhopal
[Portfolio](https://lokeshkalidindi.github.io) · [LinkedIn](https://linkedin.com/in/lokesh-kalidindi) · lokeshkalidindi@gmail.com

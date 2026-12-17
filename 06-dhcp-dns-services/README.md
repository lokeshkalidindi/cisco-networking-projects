# Project 06: DHCP, DHCP Relay & DNS Server

![Level](https://img.shields.io/badge/Level-Intermediate-blue) ![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7)

## Overview
Automate IP addressing with DHCP on a router and a central server (via relay), and resolve names with a DNS server.

## Objectives
- Configure DHCP pools and excluded addresses on a router
- Configure a central DHCP server
- Configure ip helper-address for relay
- Add DNS records and test name resolution

## Topology
![Topology](screenshots/topology.png)

**Devices:** 1 × router, 1 × switch, 1 × Server, PCs set to DHCP

## Addressing Table
| Device | Interface | IP Address | Subnet Mask | Gateway / Note |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 | — |
| Server | Fa0 | 192.168.50.10 | 255.255.255.0 | 192.168.50.1 |

> Complete this table with every device once the lab is built.

## Configuration
Key configuration areas in this project:
- ip dhcp excluded-address
- ip dhcp pool
- ip helper-address
- DNS A records

<!-- Paste the important commands for each device below. Full running-configs go in configs/ -->

### Device: <name>
```
<commands>
```

## Verification
| Test | Command | Expected Result | Result |
|---|---|---|---|
| | | | ✅ |

![Verification](screenshots/verification.png)

## Challenges & Troubleshooting
- **Problem:** …
  **Fix:** …

## Key Learnings
- …

## Files
| File | Description |
|---|---|
| `dhcp-dns-services.pkt` | Packet Tracer lab file |
| `configs/` | Running configuration of each device |
| `screenshots/` | Topology and verification screenshots |

---
[← 05 Inter-VLAN Routing (Router-on-a-Stick & Layer 3 Switch)](../05-inter-vlan-routing)  |  [07 OSPF Single-Area & Multi-Area Routing →](../07-ospf-routing)  |  [Back to all projects](../README.md)

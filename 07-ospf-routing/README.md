# Project 07: OSPF Single-Area & Multi-Area Routing

![Level](https://img.shields.io/badge/Level-Intermediate-blue) ![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7)

## Overview
Replace static routes with OSPF so routers learn routes automatically, then split the network into multiple areas.

## Objectives
- Configure OSPF with router IDs
- Advertise networks with wildcard masks
- Set passive interfaces on LAN ports
- Configure multi-area OSPF with an ABR
- Propagate a default route
- Verify neighbors and the routing table

## Topology
![Topology](screenshots/topology.png)

**Devices:** 4 × router, switches, PCs

## Addressing Table
| Device | Interface | IP Address | Subnet Mask | Gateway / Note |
|---|---|---|---|---|
| R1 | Loopback0 | 1.1.1.1 | 255.255.255.255 | Area 0 |
| R2 | Loopback0 | 2.2.2.2 | 255.255.255.255 | Area 0/1 ABR |

> Complete this table with every device once the lab is built.

## Configuration
Key configuration areas in this project:
- router ospf 1, router-id
- network … area …
- passive-interface
- default-information originate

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
| `ospf-routing.pkt` | Packet Tracer lab file |
| `configs/` | Running configuration of each device |
| `screenshots/` | Topology and verification screenshots |

---
[← 06 DHCP, DHCP Relay & DNS Server](../06-dhcp-dns-services)  |  [08 Spanning Tree & EtherChannel →](../08-stp-etherchannel)  |  [Back to all projects](../README.md)

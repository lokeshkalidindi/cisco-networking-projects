# Project 10: NAT & PAT Internet Access

![Level](https://img.shields.io/badge/Level-Intermediate-blue) ![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7)

## Overview
Give a private network internet access using static NAT for a public server and PAT for users.

## Objectives
- Mark inside/outside interfaces
- Configure static NAT for a web server
- Configure PAT (overload) for users
- Verify translations

## Topology
![Topology](screenshots/topology.png)

**Devices:** Edge router, ISP router, internal switch, PCs, web server

## Addressing Table
| Device | Interface | IP Address | Subnet Mask | Gateway / Note |
|---|---|---|---|---|
| R-Edge | G0/1 (outside) | 203.0.113.2 | 255.255.255.252 | — |
| R-Edge | G0/0 (inside) | 192.168.1.1 | 255.255.255.0 | — |

> Complete this table with every device once the lab is built.

## Configuration
Key configuration areas in this project:
- ip nat inside/outside
- ip nat inside source static
- ip nat inside source list … overload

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
| `nat-pat.pkt` | Packet Tracer lab file |
| `configs/` | Running configuration of each device |
| `screenshots/` | Topology and verification screenshots |

---
[← 09 Standard & Extended ACLs](../09-access-control-lists)  |  [11 Network Device Hardening →](../11-device-hardening)  |  [Back to all projects](../README.md)

# Project 03: Static & Default Routing

![Level](https://img.shields.io/badge/Level-Beginner-blue) ![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7)

## Overview
Connect three routers in different sites and make every LAN reachable using static routes, a default route and a floating static backup route.

## Objectives
- Configure point-to-point links between routers
- Add static routes to remote LANs
- Add a default route toward the edge router
- Configure a floating static route for backup
- Verify with show ip route and traceroute

## Topology
![Topology](screenshots/topology.png)

**Devices:** 3 × 2911 router, 3 × switch, 3 × PC

## Addressing Table
| Device | Interface | IP Address | Subnet Mask | Gateway / Note |
|---|---|---|---|---|
| R1 | G0/0 | 10.1.1.1 | 255.255.255.0 | — |
| R1 | S0/0/0 | 10.0.12.1 | 255.255.255.252 | — |
| R2 | S0/0/0 | 10.0.12.2 | 255.255.255.252 | — |

> Complete this table with every device once the lab is built.

## Configuration
Key configuration areas in this project:
- Static routes
- Default route
- Floating static route (AD 200)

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
| `static-default-routing.pkt` | Packet Tracer lab file |
| `configs/` | Running configuration of each device |
| `screenshots/` | Topology and verification screenshots |

---
[← 02 IP Subnetting & VLSM Design](../02-subnetting-vlsm)  |  [04 VLANs & 802.1Q Trunking →](../04-vlans-trunking)  |  [Back to all projects](../README.md)

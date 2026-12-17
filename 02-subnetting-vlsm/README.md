# Project 02: IP Subnetting & VLSM Design

![Level](https://img.shields.io/badge/Level-Beginner-blue) ![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7)

## Overview
Design an address plan for four departments of different sizes using VLSM, then build it so every subnet is reachable.

## Objectives
- Calculate subnets with VLSM (largest first)
- Document network, broadcast, usable range
- Apply the plan to router interfaces and PCs
- Verify each subnet can reach its gateway

## Topology
![Topology](screenshots/topology.png)

**Devices:** 1 × 2911 router, 4 × 2960 switch, PCs per department

## Addressing Table
| Device | Interface | IP Address | Subnet Mask | Gateway / Note |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.192 (/26) | — |
| R1 | G0/1 | 192.168.10.65 | 255.255.255.224 (/27) | — |
| R1 | G0/2 | 192.168.10.97 | 255.255.255.240 (/28) | — |

> Complete this table with every device once the lab is built.

## Configuration
Key configuration areas in this project:
- VLSM subnet table
- Router interface IPs
- PC addressing per subnet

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
| `subnetting-vlsm.pkt` | Packet Tracer lab file |
| `configs/` | Running configuration of each device |
| `screenshots/` | Topology and verification screenshots |

---
[← 01 Basic Switch Configuration & LAN Setup](../01-basic-switch-configuration)  |  [03 Static & Default Routing →](../03-static-default-routing)  |  [Back to all projects](../README.md)

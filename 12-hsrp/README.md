# Project 12: HSRP First-Hop Redundancy

![Level](https://img.shields.io/badge/Level-Advanced-blue) ![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7)

## Overview
Keep the default gateway available when a router fails using HSRP with priority and preemption.

## Objectives
- Configure HSRP virtual IP
- Set priority and preempt
- Track the uplink interface
- Test failover with continuous ping

## Topology
![Topology](screenshots/topology.png)

**Devices:** 2 × router, switch, PCs

## Addressing Table
| Device | Interface | IP Address | Subnet Mask | Gateway / Note |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.1.2 | 255.255.255.0 | Active |
| R2 | G0/0 | 192.168.1.3 | 255.255.255.0 | Standby |
| Virtual | — | 192.168.1.1 | 255.255.255.0 | HSRP VIP |

> Complete this table with every device once the lab is built.

## Configuration
Key configuration areas in this project:
- standby 1 ip
- standby 1 priority / preempt
- standby 1 track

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
| `hsrp.pkt` | Packet Tracer lab file |
| `configs/` | Running configuration of each device |
| `screenshots/` | Topology and verification screenshots |

---
[← 11 Network Device Hardening](../11-device-hardening)  |  [13 Wireless LAN with Guest Isolation →](../13-wireless-network)  |  [Back to all projects](../README.md)

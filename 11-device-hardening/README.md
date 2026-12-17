# Project 11: Network Device Hardening

![Level](https://img.shields.io/badge/Level-Intermediate-blue) ![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7)

## Overview
Harden routers and switches against common attacks: replace Telnet with SSH, lock down ports and stop rogue DHCP.

## Objectives
- Configure SSH v2 with local users
- Configure port security (sticky MAC, violation modes)
- Enable DHCP snooping
- Enable Dynamic ARP Inspection
- Shut and park unused ports in a blackhole VLAN

## Topology
![Topology](screenshots/topology.png)

**Devices:** Router, 2 × switch, PCs, rogue DHCP server

## Addressing Table
| Device | Interface | IP Address | Subnet Mask | Gateway / Note |
|---|---|---|---|---|
| SW1 | VLAN 99 | 192.168.99.2 | 255.255.255.0 | 192.168.99.1 |

> Complete this table with every device once the lab is built.

## Configuration
Key configuration areas in this project:
- crypto key generate rsa, transport input ssh
- switchport port-security
- ip dhcp snooping
- ip arp inspection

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
| `device-hardening.pkt` | Packet Tracer lab file |
| `configs/` | Running configuration of each device |
| `screenshots/` | Topology and verification screenshots |

---
[← 10 NAT & PAT Internet Access](../10-nat-pat)  |  [12 HSRP First-Hop Redundancy →](../12-hsrp)  |  [Back to all projects](../README.md)

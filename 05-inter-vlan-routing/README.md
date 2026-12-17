# Project 05: Inter-VLAN Routing (Router-on-a-Stick & Layer 3 Switch)

![Level](https://img.shields.io/badge/Level-Intermediate-blue) ![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7)

## Overview
Allow traffic between VLANs, first with router subinterfaces, then with SVIs on a multilayer switch, and compare both.

## Objectives
- Configure router subinterfaces with dot1Q encapsulation
- Configure SVIs and ip routing on a 3560
- Set PC gateways per VLAN
- Verify routing between VLANs

## Topology
![Topology](screenshots/topology.png)

**Devices:** 1 × 2911 router, 1 × 3560 L3 switch, 2 × 2960, PCs

## Addressing Table
| Device | Interface | IP Address | Subnet Mask | Gateway / Note |
|---|---|---|---|---|
| R1 | G0/0.10 | 192.168.10.1 | 255.255.255.0 | — |
| R1 | G0/0.20 | 192.168.20.1 | 255.255.255.0 | — |
| MLS1 | VLAN 30 | 192.168.30.1 | 255.255.255.0 | — |

> Complete this table with every device once the lab is built.

## Configuration
Key configuration areas in this project:
- Subinterfaces + encapsulation dot1Q
- ip routing on L3 switch
- interface vlan X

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
| `inter-vlan-routing.pkt` | Packet Tracer lab file |
| `configs/` | Running configuration of each device |
| `screenshots/` | Topology and verification screenshots |

---
[← 04 VLANs & 802.1Q Trunking](../04-vlans-trunking)  |  [06 DHCP, DHCP Relay & DNS Server →](../06-dhcp-dns-services)  |  [Back to all projects](../README.md)

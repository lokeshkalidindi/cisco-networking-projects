# Project 04: VLANs & 802.1Q Trunking

![Level](https://img.shields.io/badge/Level-Beginner-blue) ![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7)

## Overview
Segment a network into department VLANs across two switches and carry them over a trunk link.

## Objectives
- Create VLANs and name them
- Assign access ports
- Configure 802.1Q trunk and native VLAN
- Restrict allowed VLANs on the trunk
- Verify isolation between VLANs

## Topology
![Topology](screenshots/topology.png)

**Devices:** 2 × 2960 switch, 6 × PC

## Addressing Table
| Device | Interface | IP Address | Subnet Mask | Gateway / Note |
|---|---|---|---|---|
| PC1 | Fa0 | 192.168.10.10 | 255.255.255.0 | VLAN 10 – Sales |
| PC2 | Fa0 | 192.168.20.10 | 255.255.255.0 | VLAN 20 – HR |
| PC3 | Fa0 | 192.168.30.10 | 255.255.255.0 | VLAN 30 – IT |

> Complete this table with every device once the lab is built.

## Configuration
Key configuration areas in this project:
- vlan / name
- switchport mode access
- switchport mode trunk, native VLAN 99
- switchport trunk allowed vlan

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
| `vlans-trunking.pkt` | Packet Tracer lab file |
| `configs/` | Running configuration of each device |
| `screenshots/` | Topology and verification screenshots |

---
[← 03 Static & Default Routing](../03-static-default-routing)  |  [05 Inter-VLAN Routing (Router-on-a-Stick & Layer 3 Switch) →](../05-inter-vlan-routing)  |  [Back to all projects](../README.md)

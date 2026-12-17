# Project 08: Spanning Tree & EtherChannel

![Level](https://img.shields.io/badge/Level-Intermediate-blue) ![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7)

## Overview
Build a redundant switched network, control loop prevention with Rapid PVST+, and bundle links with LACP EtherChannel.

## Objectives
- Observe STP root election
- Set root bridge priority per VLAN
- Enable PortFast and BPDU Guard on access ports
- Configure LACP EtherChannel
- Test failover by shutting a link

## Topology
![Topology](screenshots/topology.png)

**Devices:** 3 × 2960 / 3560 switches in a triangle, PCs

## Addressing Table
| Device | Interface | IP Address | Subnet Mask | Gateway / Note |
|---|---|---|---|---|
| SW1 | — | — | — | Root for VLAN 10 |
| SW2 | — | — | — | Root for VLAN 20 |

> Complete this table with every device once the lab is built.

## Configuration
Key configuration areas in this project:
- spanning-tree mode rapid-pvst
- spanning-tree vlan X root primary
- PortFast + BPDU Guard
- channel-group X mode active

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
| `stp-etherchannel.pkt` | Packet Tracer lab file |
| `configs/` | Running configuration of each device |
| `screenshots/` | Topology and verification screenshots |

---
[← 07 OSPF Single-Area & Multi-Area Routing](../07-ospf-routing)  |  [09 Standard & Extended ACLs →](../09-access-control-lists)  |  [Back to all projects](../README.md)

# Project 09: Standard & Extended ACLs

![Level](https://img.shields.io/badge/Level-Intermediate-blue) ![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7)

## Overview
Enforce security policy with ACLs: limit who can reach the finance server, block unwanted services and secure VTY access.

## Objectives
- Write standard ACLs and place them near the destination
- Write extended ACLs and place them near the source
- Use named ACLs
- Restrict VTY access with access-class
- Verify with show access-lists hit counters

## Topology
![Topology](screenshots/topology.png)

**Devices:** 2 × router, switches, PCs, servers

## Addressing Table
| Device | Interface | IP Address | Subnet Mask | Gateway / Note |
|---|---|---|---|---|
| Finance Server | Fa0 | 192.168.40.10 | 255.255.255.0 | 192.168.40.1 |

> Complete this table with every device once the lab is built.

## Configuration
Key configuration areas in this project:
- access-list (standard/extended)
- ip access-list extended NAME
- ip access-group in/out
- access-class on VTY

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
| `access-control-lists.pkt` | Packet Tracer lab file |
| `configs/` | Running configuration of each device |
| `screenshots/` | Topology and verification screenshots |

---
[← 08 Spanning Tree & EtherChannel](../08-stp-etherchannel)  |  [10 NAT & PAT Internet Access →](../10-nat-pat)  |  [Back to all projects](../README.md)

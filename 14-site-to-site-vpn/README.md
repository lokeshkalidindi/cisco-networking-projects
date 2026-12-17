# Project 14: Site-to-Site IPsec VPN

![Level](https://img.shields.io/badge/Level-Advanced-blue) ![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7)

## Overview
Encrypt traffic between headquarters and a branch over the internet with an IPsec site-to-site VPN.

## Objectives
- Configure ISAKMP (phase 1) policy
- Configure IPsec transform set (phase 2)
- Define interesting traffic with an ACL
- Apply the crypto map
- Verify the tunnel and encrypted packets

## Topology
![Topology](screenshots/topology.png)

**Devices:** HQ router, Branch router, ISP router, LANs

## Addressing Table
| Device | Interface | IP Address | Subnet Mask | Gateway / Note |
|---|---|---|---|---|
| R-HQ | G0/1 | 198.51.100.1 | 255.255.255.252 | — |
| R-BR | G0/1 | 198.51.100.5 | 255.255.255.252 | — |

> Complete this table with every device once the lab is built.

## Configuration
Key configuration areas in this project:
- crypto isakmp policy
- crypto ipsec transform-set
- crypto map
- show crypto isakmp sa / ipsec sa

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
| `site-to-site-vpn.pkt` | Packet Tracer lab file |
| `configs/` | Running configuration of each device |
| `screenshots/` | Topology and verification screenshots |

---
[← 13 Wireless LAN with Guest Isolation](../13-wireless-network)  |  [15 Network Monitoring: Syslog, SNMP & NTP →](../15-network-monitoring)  |  [Back to all projects](../README.md)

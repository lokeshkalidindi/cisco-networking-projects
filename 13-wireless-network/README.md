# Project 13: Wireless LAN with Guest Isolation

![Level](https://img.shields.io/badge/Level-Advanced-blue) ![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7)

## Overview
Deploy secure corporate Wi-Fi (WPA2) and a separate guest network that can reach only the internet.

## Objectives
- Configure WLC / wireless router SSIDs
- Apply WPA2-PSK / WPA2-Enterprise with RADIUS
- Map SSIDs to VLANs
- Block guest VLAN from internal networks with ACLs

## Topology
![Topology](screenshots/topology.png)

**Devices:** WLC or wireless router, LAPs, RADIUS server, laptops

## Addressing Table
| Device | Interface | IP Address | Subnet Mask | Gateway / Note |
|---|---|---|---|---|
| WLC | Mgmt | 192.168.99.10 | 255.255.255.0 | 192.168.99.1 |

> Complete this table with every device once the lab is built.

## Configuration
Key configuration areas in this project:
- SSID ↔ VLAN mapping
- WPA2 settings
- Guest ACL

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
| `wireless-network.pkt` | Packet Tracer lab file |
| `configs/` | Running configuration of each device |
| `screenshots/` | Topology and verification screenshots |

---
[← 12 HSRP First-Hop Redundancy](../12-hsrp)  |  [14 Site-to-Site IPsec VPN →](../14-site-to-site-vpn)  |  [Back to all projects](../README.md)

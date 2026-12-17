# Project 15: Network Monitoring: Syslog, SNMP & NTP

![Level](https://img.shields.io/badge/Level-Advanced-blue) ![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7)

## Overview
Centralise logs and keep device time in sync so events can be investigated, the base for SOC monitoring.

## Objectives
- Configure NTP server and clients
- Send logs to a Syslog server with timestamps
- Configure SNMP community strings
- Generate and review events

## Topology
![Topology](screenshots/topology.png)

**Devices:** Routers, switches, Server (Syslog/NTP)

## Addressing Table
| Device | Interface | IP Address | Subnet Mask | Gateway / Note |
|---|---|---|---|---|
| Server | Fa0 | 192.168.50.20 | 255.255.255.0 | 192.168.50.1 |

> Complete this table with every device once the lab is built.

## Configuration
Key configuration areas in this project:
- ntp server
- logging host / service timestamps
- snmp-server community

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
| `network-monitoring.pkt` | Packet Tracer lab file |
| `configs/` | Running configuration of each device |
| `screenshots/` | Topology and verification screenshots |

---
[← 14 Site-to-Site IPsec VPN](../14-site-to-site-vpn)  |  [16 Capstone: Secure Enterprise Network →](../16-capstone-enterprise-network)  |  [Back to all projects](../README.md)

# Project 01: Basic Switch Configuration & LAN Setup

![Level](https://img.shields.io/badge/Level-Beginner-blue) ![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7)

## Overview
This project builds a small Local Area Network (LAN) with one Cisco 2960 switch and three PCs. Beyond basic connectivity, the switch is secured and prepared for remote management. These baseline settings are applied to every Cisco switch in a real network before it goes into production.

## Objectives
- Assign static IP addresses to end devices
- Set the switch hostname and a legal warning banner
- Secure console, privileged EXEC and remote (VTY) access with passwords
- Encrypt all plain-text passwords in the configuration
- Configure a management IP (SVI) and default gateway on the switch
- Verify end-to-end connectivity and save the configuration

## Topology
![Topology](screenshots/topology.png)

**Devices:** 1 × Cisco 2960 switch, 3 × PC
**Cabling:** Copper straight-through (PC Fa0 → SW1 Fa0/1–Fa0/3)

## Addressing Table
| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| SW1 | VLAN 1 | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| PC1 | Fa0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC2 | Fa0 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| PC3 | Fa0 | 192.168.1.12 | 255.255.255.0 | 192.168.1.1 |

## Configuration

### 1. Basic settings
```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# no ip domain-lookup
SW1(config)# banner motd #Authorized access only. Violators will be prosecuted.#
```

### 2. Secure access
```
SW1(config)# enable secret class
SW1(config)# line console 0
SW1(config-line)# password cisco
SW1(config-line)# login
SW1(config-line)# logging synchronous
SW1(config-line)# exit
SW1(config)# line vty 0 15
SW1(config-line)# password cisco
SW1(config-line)# login
SW1(config-line)# exit
SW1(config)# service password-encryption
```

### 3. Management interface
```
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.1.1
```

### 4. Save configuration
```
SW1# copy running-config startup-config
```

### 5. PC configuration
Desktop → IP Configuration → set IP, mask and gateway as in the addressing table.

Full configuration: [`configs/SW1.txt`](configs/SW1.txt)

## Verification
| Test | Command | Expected Result | Result |
|---|---|---|---|
| PC1 → PC2 | `ping 192.168.1.11` | Replies received | ✅ |
| PC1 → PC3 | `ping 192.168.1.12` | Replies received | ✅ |
| PC1 → SW1 | `ping 192.168.1.2` | Replies received | ✅ |
| Remote access | `telnet 192.168.1.2` from PC1 | Banner + password prompt | ✅ |
| Passwords encrypted | `show running-config` | Passwords shown as type 7 / secret 5 | ✅ |
| SVI up | `show ip interface brief` | Vlan1 up/up with 192.168.1.2 | ✅ |
| MAC learning | `show mac address-table` | 3 PC MACs on Fa0/1–Fa0/3 | ✅ |

![Ping test](screenshots/ping-test.png)
![show ip interface brief](screenshots/show-ip-int-brief.png)

## Challenges & Troubleshooting
- **Problem:** VLAN 1 interface stayed *down/down* after configuring the IP.
  **Fix:** An SVI comes up only when at least one port in that VLAN is active. Connecting a PC and running `no shutdown` on `interface vlan 1` brought it up.
- **Problem:** Typing a wrong command froze the CLI for several seconds.
  **Fix:** The switch was trying to resolve it as a hostname via DNS. `no ip domain-lookup` stops this.

## Key Learnings
- A Layer 2 switch needs an IP address (on an SVI) only for management, not to forward frames.
- `enable secret` uses a strong hash and overrides `enable password`.
- `service password-encryption` only applies weak type-7 encryption; it hides passwords from casual viewing.
- The switch builds its MAC address table automatically by reading the source MAC of incoming frames.
- Telnet sends passwords in clear text; it is replaced with SSH in [Project 11](../11-device-hardening).

## Files
| File | Description |
|---|---|
| `basic-switch-configuration.pkt` | Packet Tracer lab file |
| `configs/SW1.txt` | SW1 running configuration |
| `screenshots/` | Topology and verification screenshots |

---
[02 IP Subnetting & VLSM Design →](../02-subnetting-vlsm)  |  [Back to all projects](../README.md)

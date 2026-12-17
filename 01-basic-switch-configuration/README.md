# Project 01: Basic Switch Configuration & LAN Setup

![Level](https://img.shields.io/badge/Level-Beginner-blue) ![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7) ![Status](https://img.shields.io/badge/Status-Completed-success)

## Overview
In this project I built a small Local Area Network (LAN) with one Cisco 2960 switch and three PCs, then applied the baseline configuration every Cisco switch receives before going into production: a hostname, a legal banner, passwords on every access method, password encryption, and a management IP address for remote administration. Finally, I verified connectivity, remote access and the switch's MAC learning.

## Objectives
- Build a LAN with one switch and three PCs
- Assign static IP addresses to the PCs
- Set the switch hostname and a login warning banner
- Secure privileged mode, console access and remote (VTY) access with passwords
- Encrypt plain-text passwords in the configuration
- Give the switch a management IP (SVI) and a default gateway
- Verify connectivity, remote login and MAC address learning
- Save the configuration

## Topology
![Topology](screenshots/01-topology.png)

**Devices:** 1 × Cisco 2960 switch, 3 × PC
**Cabling:** Copper straight-through (PC Fa0 → SW1 Fa0/1, Fa0/2, Fa0/3)

## Addressing Table
| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| SW1 | VLAN 1 (SVI) | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| PC0 | Fa0 → SW1 Fa0/1 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | Fa0 → SW1 Fa0/2 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| PC2 | Fa0 → SW1 Fa0/3 | 192.168.1.12 | 255.255.255.0 | 192.168.1.1 |

> 192.168.1.1 is reserved for a router that will be added in a later project.

## Configuration

### 1. Enter configuration mode and set the hostname
```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# no ip domain-lookup
```
`no ip domain-lookup` stops the switch from trying to resolve mistyped commands as hostnames, which freezes the CLI.

### 2. Login banner
```
SW1(config)# banner motd #authorised access only.visitors will be prosecuted#
```
Displays a legal warning to anyone who connects.

### 3. Secure privileged mode
```
SW1(config)# enable secret class
```
Protects privileged EXEC mode with a strongly hashed password.

### 4. Secure console access
```
SW1(config)# line console 0
SW1(config-line)# password cisco
SW1(config-line)# login
SW1(config-line)# logging synchronous
SW1(config-line)# exit
```

### 5. Secure remote (VTY) access
```
SW1(config)# line vty 0 15
SW1(config-line)# password cisco
SW1(config-line)# login
SW1(config-line)# exit
```
The running configuration shows this as two blocks, `line vty 0 4` and `line vty 5 15`.

### 6. Encrypt passwords
```
SW1(config)# service password-encryption
```
Hides the plain-text console and VTY passwords in the configuration (type 7).

### 7. Management IP and default gateway
```
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.1.1
```

### 8. Save the configuration
```
SW1(config)# end
SW1# copy running-config startup-config
```

### 9. PC configuration
Each PC (PC0, PC1, PC2): **Desktop → IP Configuration → Static**, using the values in the addressing table.

📄 Full configuration: [`configs/SW1.txt`](configs/SW1.txt)

## Verification
| Test | Command | Expected Result | Result |
|---|---|---|---|
| PC0 → PC1 | `ping 192.168.1.11` | Replies received | ✅ |
| PC1 → PC2 | `ping 192.168.1.12` | Replies received | ✅ |
| PC2 → PC0 | `ping 192.168.1.10` | Replies received | ✅ |
| Remote login | `telnet 192.168.1.2` from PC0 | Banner, VTY password, enable secret | ✅ |
| Interfaces up | `show ip interface brief` | Fa0/1–3 and Vlan1 up/up | ✅ |
| MAC learning | `show mac address-table` | All 3 PC MACs learned on Fa0/1–3 | ✅ |
| Passwords hidden | `show running-config` | Type 7 / secret 5 passwords | ✅ |

**Ping tests**

| PC0 → PC1 | PC1 → PC2 | PC2 → PC0 |
|---|---|---|
| ![PC0 to PC1](screenshots/02-ping-pc0-to-pc1.png) | ![PC1 to PC2](screenshots/02-ping-pc1-to-pc2.png) | ![PC2 to PC0](screenshots/02-ping-pc2-to-pc0.png) |

**Telnet from PC0 to SW1**
![Telnet](screenshots/03-telnet-to-sw1.png)

**Interface status**
![show ip interface brief](screenshots/04-show-ip-int-brief.png)

**MAC address table**
![show mac address-table](screenshots/05-show-mac-add-table.png)

**Running configuration: banner, console and VTY lines with encrypted passwords**
![show running-config](screenshots/06-show-running-config.png)

## Challenges & Troubleshooting
- **Problem:** `copy running-config startup-config` returned `% Invalid input detected`.
  **Cause:** The command was entered in global configuration mode (`SW1(config)#`).
  **Fix:** Returned to privileged EXEC mode with `end` before saving (or used `do copy running-config startup-config`).
- **Problem:** A mistyped command froze the CLI with `Translating "..."...domain server`.
  **Cause:** The switch treated the typo as a hostname and tried a DNS lookup.
  **Fix:** `no ip domain-lookup`.
- **Problem:** `show mac address-table` listed only one PC (Fa0/1) instead of three.
  **Cause:** MAC address entries **age out after 300 seconds** without traffic; the earlier pings were more than 5 minutes old.
  **Fix:** Generated fresh traffic by pinging every device, then ran the command immediately. All three PCs appeared on Fa0/1–3.

## Key Learnings
- A switch forwards frames using **MAC addresses**; it learns them automatically from the source MAC of incoming frames, and **removes them after 5 minutes of inactivity** (MAC aging).
- Switch ports don't need IP addresses. The switch gets one IP on a **virtual interface (SVI, VLAN 1)**, used only for management.
- There are three ways into a switch: **console**, **VTY** (remote) and **enable** (privileged mode), and each needs its own password.
- `password` sets a line password, but `login` is required to enforce it.
- `enable secret` is hashed strongly; `service password-encryption` (type 7) only hides passwords from casual viewing.
- **running-config** lives in RAM and is lost on reboot; it must be saved to **startup-config** (NVRAM).
- **Telnet sends passwords in plain text**. It will be replaced with SSH in [Project 11](../11-device-hardening).

## Files
| File | Description |
|---|---|
| [`basic-switch-configuration.pkt`](basic-switch-configuration.pkt) | Packet Tracer lab file |
| [`configs/SW1.txt`](configs/SW1.txt) | SW1 running configuration |
| [`screenshots/`](screenshots/) | Topology and verification screenshots |

---
[02 IP Subnetting & VLSM Design →](../02-subnetting-vlsm)  |  [Back to all projects](../README.md)

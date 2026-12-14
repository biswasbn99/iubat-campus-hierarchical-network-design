# Enterprise Multi-Site Network Design: Inspire IT Solutions

![Course](https://img.shields.io/badge/Course-CSC%20465%3A%20Data%20Communication%20%26%20Computer%20Networks-00599C?style=flat-square)
![Simulator](https://img.shields.io/badge/Simulation-Cisco%20Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-3--Tier%20Hierarchical%20%26%20Collapsed%20Core-2EA44F?style=flat-square)
![Security](https://img.shields.io/badge/Security-IPsec%20VPN%20%7C%20SSL%20VPN%20%7C%20ACLs%20%7C%20WPA3-D73A49?style=flat-square)

A production-oriented enterprise network architecture and simulation for **Inspire IT Solutions**, a mid-sized software engineering firm with a **Dhaka Headquarters**, a **Chattogram Branch Office**, and a **distributed remote engineering team** across Bangladesh.

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Organizational Requirements](#-organizational-requirements)
- [Network Architecture](#-network-architecture)
- [Hardware Inventory](#-hardware-inventory)
- [IP Addressing Plan](#-ip-addressing-plan)
- [Inter-Office WAN & VPN](#-inter-office-wan--vpn)
- [Security & Access Control](#-security--access-control)
- [Known Limitations & Next Steps](#-known-limitations--next-steps)

---

## 🎯 Project Overview

Modern software organizations need isolated broadcast domains, predictable bandwidth, and encrypted wide-area communication rather than a flat, unsegmented LAN. This project delivers an end-to-end design covering:

- Physical and logical topology
- IPv4 Variable Length Subnet Masking (VLSM) and IPv6 dual-stack readiness
- Site-to-site IPsec VPN and remote-access SSL VPN
- Extended ACL-based firewalling
- Segmented enterprise wireless (staff vs. guest)
- QoS using Class-Based Weighted Fair Queuing (CBWFQ)

**🔗 Interactive topology diagram:** [View on Lucidchart](https://lucid.app/lucidchart/5812536b-1e8c-47ea-b60f-5fec269e592f/edit?invitationId=inv_436c4496-539e-48d8-bd87-4c4686097a27&page=0_0#)

---

## 🏢 Organizational Requirements

Every department includes a **mandatory 20% capacity buffer** to support two years of projected growth.

| Location | Department / Zone | Base Devices | 2-Year Target (+20%) | Primary Function |
| :--- | :--- | :---: | :---: | :--- |
| **Dhaka (HQ)** | Administration | 20 | 24 | Executive and administrative workstations |
| **Dhaka (HQ)** | Development | 50 | 60 | High-throughput software engineering nodes |
| **Dhaka (HQ)** | Testing | 30 | 36 | Isolated QA and test execution environments |
| **Dhaka (HQ)** | Central Data Center | Servers | Scalable | Code repositories, build engines, shared apps |
| **Chattogram** | Sales & Marketing | 20 | 24 | Client acquisition and digital asset management |
| **Chattogram** | Customer Support | 30 | 36 | High-concurrency external helpdesk operations |
| **Chattogram** | Local Storage Array | NAS | Scalable | On-premise snapshots and local branch data |
| **Remote (BD)** | Distributed Developers | 10 | 12+ | Remote access to the Dhaka Data Center |

---

## 🏗️ Network Architecture

### Dhaka Headquarters: Three-Tier Hierarchical Campus LAN

| Layer | Responsibilities |
| :--- | :--- |
| **Core** | High-speed, low-latency switching across the enterprise spine with minimal packet-inspection overhead |
| **Distribution** | Inter-VLAN routing, ACL policy enforcement, QoS marking, and path redundancy |
| **Access** | End-user and wireless AP connectivity, IEEE 802.1Q VLAN tagging, Layer 2 port security |

### Chattogram Branch: Collapsed Core

A cost-optimized design that merges core and distribution functions on multilayer switches while preserving full departmental fault isolation.

### Wireless

Ceiling-mounted dual-band access points are centrally managed by a wireless LAN controller, separating internal staff traffic from guest traffic (Guest VLAN 70).

---

## 🧰 Hardware Inventory

| Role | Model | Purpose |
| :--- | :--- | :--- |
| Edge gateway router | Cisco ISR 4331/K9 | WAN termination, stateful ACL filtering, hardware-accelerated IPsec (Dhaka and Chattogram) |
| Core / distribution switch | Cisco Catalyst 3650-24TS-E | Line-rate Layer 3 inter-VLAN routing |
| Access switch | Cisco Catalyst 2960 Plus | 802.1Q trunking, sticky-MAC port security |
| Wireless access point | Cisco Aironet 1852i | Dual-band staff/guest wireless |
| Wireless controller | Cisco WLC 3504 | Central AP management and SSID segmentation |

---

## 🌐 IP Addressing Plan

### IPv4 VLSM Allocation

Base block: `192.168.12.0/24`, plus `192.168.13.0/24` for data center and storage.

| Site | Segment | VLAN | Base Hosts | Required (+20%) | Mask | Usable | Network | Host Range |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| Dhaka HQ | Development | 20 | 50 | 60 | `/26` | 62 | `192.168.12.0/26` | `.1 – .62` |
| Dhaka HQ | Testing (QA) | 30 | 30 | 36 | `/26` | 62 | `192.168.12.64/26` | `.65 – .126` |
| Chattogram | Customer Support | 60 | 30 | 36 | `/26` | 62 | `192.168.12.128/26` | `.129 – .190` |
| Dhaka HQ | Administration | 10 | 20 | 24 | `/27` | 30 | `192.168.12.192/27` | `.193 – .222` |
| Chattogram | Sales & Marketing | 50 | 20 | 24 | `/27` | 30 | `192.168.12.224/27` | `.225 – .254` |
| Dhaka HQ | Central Data Center | 40 | Servers | n/a | `/28` | 14 | `192.168.13.0/28` | `.1 – .14` |
| Chattogram | Local Storage Array | 65 | NAS | n/a | `/29` | 6 | `192.168.13.16/29` | `.17 – .22` |
| Remote | SSL VPN Client Pool | n/a | 10 | 12+ | `/24` | 254 | `10.10.12.0/24` | Dynamic pool |
| Both | Guest Wireless | 70 | n/a | n/a | TBD | TBD | TBD | TBD |

### IPv6 Dual-Stack Plan

A `/64` is assigned per VLAN under the organization prefix `2001:DB8:12::/48` (the `2001:DB8::/32` documentation range, used here for simulation).

| Site / Scope | Block | VLAN | Segment | Prefix |
| :--- | :--- | :---: | :--- | :--- |
| Dhaka | `2001:DB8:12:0000::/52` | 10 | Administration | `2001:DB8:12:10::/64` |
| Dhaka | | 20 | Development | `2001:DB8:12:20::/64` |
| Dhaka | | 30 | Testing | `2001:DB8:12:30::/64` |
| Dhaka | | 40 | Central Data Center | `2001:DB8:12:40::/64` |
| Chattogram | `2001:DB8:12:1000::/52` | 50 | Sales & Marketing | `2001:DB8:12:1050::/64` |
| Chattogram | | 60 | Customer Support | `2001:DB8:12:1060::/64` |
| Chattogram | | 65 | Local Storage Array | `2001:DB8:12:1065::/64` |
| Both sites | n/a | 70 | Guest Wireless | `2001:DB8:12:7000::/64` |

---

## 🔗 Inter-Office WAN & VPN

Dedicated point-to-point leased lines and MPLS were evaluated against cost, scalability, and ISP redundancy. **Site-to-site IPsec VPN over business broadband** was selected to link Dhaka and Chattogram.

### ISAKMP Phase 1 (IKE) Policy

| Parameter | Value |
| :--- | :--- |
| Encryption | AES-256 |
| Integrity hash | SHA-256 |
| Authentication | Pre-shared key (PSK) |
| Key exchange | Diffie-Hellman Group 14 (2048-bit) |
| SA lifetime | 86,400 seconds (24 hours) |

### IPsec Phase 2 Transform Set

| Parameter | Value |
| :--- | :--- |
| Protocol | ESP |
| Cipher / integrity | `esp-aes` + `esp-sha256-hmac` |
| Crypto ACL | Matches inter-office subnet traffic between Dhaka and Chattogram so it travels only through the encrypted tunnel |

### Remote Access

Remote developers connect through an **SSL VPN gateway** and receive addresses from the `10.10.12.0/24` pool to reach the Dhaka Data Center.

---

## 🛡️ Security & Access Control

### Data Center Edge Firewall (Extended ACL)

An extended ACL on the Dhaka gateway protects the server subnet `192.168.13.0/28`. Administration and Development are permitted; everything else, including Testing and Guest, is denied access to the servers.

```ios
ip access-list extended DATA_CENTER_FIREWALL
 remark Permit Administration workstations
 permit ip 192.168.12.192 0.0.0.31 192.168.13.0 0.0.0.15
 remark Permit Development workstations
 permit ip 192.168.12.0 0.0.0.63 192.168.13.0 0.0.0.15
 remark Deny all other sources (Testing, Guest, etc.) to the servers
 deny ip any 192.168.13.0 0.0.0.15
 remark Permit all remaining traffic
 permit ip any any
exit

interface GigabitEthernet0/0/0.40
 ip access-group DATA_CENTER_FIREWALL out
exit
```

### Additional Controls

- **Layer 2:** 802.1Q segmentation and sticky-MAC port security on access switches
- **Wireless:** WPA3 with separate staff and guest SSIDs
- **WAN:** AES-256 / SHA-256 IPsec between sites
- **QoS:** CBWFQ to prioritize business-critical traffic

---

## 🚧 Known Limitations & Next Steps

- **Guest VLAN 70** has no IPv4 subnet yet; assign one (for example `192.168.14.0/24`).
- **Chattogram and VPN access to the data center:** the ACL above denies every source not explicitly permitted, which also blocks the Chattogram subnets and the `10.10.12.0/24` VPN pool. If remote developers and branch staff need server access, add `permit` entries for them before the `deny`.
- **QoS (CBWFQ) and wireless configuration** are described at design level only; add class maps, policy maps, and SSID settings once finalized.
- **Crypto ACL and tunnel configs** should be added as IOS snippets for reproducibility in Packet Tracer.

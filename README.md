<p align="center">
  <img src="https://img.shields.io/badge/Cisco%20Packet%20Tracer-8.x-1BA0D7?logo=cisco&logoColor=white" alt="Cisco Packet Tracer">
  <img src="https://img.shields.io/badge/Course-CSC%20466%20(CN%20Lab)-006699" alt="Course">
  <img src="https://img.shields.io/badge/Institution-IUBAT-2E7D32" alt="Institution">
  <img src="https://img.shields.io/badge/Architecture-3--Tier%20Hierarchical%20LAN-orange" alt="Network Architecture">
</p>

# IUBAT Campus Hierarchical Network Design & Simulation

A scalable **three-tier hierarchical LAN** designed and simulated in Cisco Packet Tracer for the **12th Floor of the Main Academic Building** at the **International University of Business Agriculture and Technology (IUBAT)**.

The project demonstrates hierarchical network design, IPv4 addressing, CIDR subnetting, VLAN segmentation, IEEE 802.1Q trunking, Router-on-a-Stick inter-VLAN routing, and connectivity testing.

Developed for **CSC 466: Data Communication and Computer Networks Lab (Spring 2026)** under the supervision of **Mahedi Hasan**, Lecturer, Department of Computer Science and Engineering, IUBAT.

---

## Table of Contents

- [Objectives](#objectives)
- [Network Architecture](#network-architecture)
- [Network Topology](#network-topology)
- [IP Addressing and VLANs](#ip-addressing-and-vlans)
- [Design Decisions](#design-decisions)
- [Security and Traffic Management](#security-and-traffic-management)
- [Scalability](#scalability)
- [Verification and Testing](#verification-and-testing)
- [Tools and Technologies](#tools-and-technologies)
- [Resources](#resources)

---

## Objectives

Design and simulate a reliable, logically segmented, and scalable campus network that connects multiple academic and administrative departments.

- **Hierarchical design:** Build a Core, Distribution, and Access architecture.
- **Segmentation:** Configure four VLANs to separate departmental traffic and shrink broadcast domains.
- **Inter-VLAN routing:** Enable communication between VLANs using Router-on-a-Stick.
- **Address management:** Apply structured IPv4 addressing with CIDR notation.
- **Security:** Isolate departments and centralize routing at a single boundary.
- **Scalability:** Reserve at least 20% spare IP and switch-port capacity.
- **Verification:** Validate the network with Cisco IOS commands and Packet Tracer simulation.

---

## Network Architecture

| Layer | Device(s) | Role |
| ----- | --------- | ---- |
| Perimeter / Routing | `Router0` | Gateway between internal VLANs and the simulated external network; hosts 802.1Q sub-interfaces for inter-VLAN routing |
| Core | `Switch2` | Central backbone; aggregates both distribution switches and links them to the router |
| Distribution | `Switch3`, `Switch4` | Split the floor into East and West zones; carry VLAN-tagged traffic over 802.1Q trunks |
| Access | `Switch10`, `Switch20`, `Switch30`, `Switch40` | Connect end-user workstations |

**Router0**
- Provides inter-VLAN routing through 802.1Q sub-interfaces.
- Connects to the external web server network (`200.10.10.0/24`) on a separate interface.

**Access layer**
- Each switch serves 8 workstations on FastEthernet ports `Fa0/1–Fa0/8`.
- `Fa0/9` is the uplink trunk.
- Four lab zones: `LabEastA`, `LabEastB`, `LabWestA`, `LabWestB`.
- **Total endpoints:** 32 workstations.

---

## Network Topology

- **Interactive diagram:** [View on Lucidchart](https://lucid.app/lucidchart/c5288890-36a1-4716-a0f7-dd8edbe65dbb/edit?invitationId=inv_72f0ba73-d0ba-4d74-87cd-8ccdcf888dfe&page=0_0#)
- **Local copy:** [`diagrams/network-topology-diagram.pdf`](diagrams/network-topology-diagram.pdf)

The diagram shows the hierarchy from the perimeter router down through the core, distribution, and access switches to the connected workstations.

---

## IP Addressing and VLANs

### Internal network

| Parameter | Value |
| --------- | ----- |
| Network address | `192.168.12.0/26` |
| Subnet mask | `255.255.255.192` |
| Default gateway | `192.168.12.1` |
| Broadcast address | `192.168.12.63` |
| Total addresses | 64 (2^(32−26) = 2^6) |
| Usable hosts | 62 (64 − 2) |

### Departmental VLANs

| Department | VLAN | Access ports | Host range | Gateway |
| ---------- | ---: | ------------ | ---------- | ------- |
| Human Resources | 10 | `Fa0/1–Fa0/8` | `192.168.12.2 – 192.168.12.9` | `192.168.12.1` |
| Accounts | 20 | `Fa0/1–Fa0/8` | `192.168.12.10 – 192.168.12.17` | `192.168.12.1` |
| IT | 30 | `Fa0/1–Fa0/8` | `192.168.12.18 – 192.168.12.25` | `192.168.12.1` |
| Administration | 40 | `Fa0/1–Fa0/8` | `192.168.12.26 – 192.168.12.33` | `192.168.12.1` |

### External network

| Parameter | Value |
| --------- | ----- |
| Network address | `200.10.10.0/24` |
| Subnet mask | `255.255.255.0` |
| Purpose | Simulated external web server |
| Connection | Dedicated `Router0` interface |

> **Known limitation:** All four VLANs share one `/26` and one gateway. A conventional Router-on-a-Stick design assigns each VLAN its own subnet and a matching sub-interface gateway (for example, `Gi0/0.10`, `Gi0/0.20`). The table above documents the host allocation as implemented in the lab. For a production deployment, split the address space into one subnet per VLAN (for example, four `/27` subnets).

---

## Design Decisions

### Static IPv4 addressing
Static addresses give predictable host identification, simpler troubleshooting, and make IP-based access control easier to apply.

### IPv4-only deployment
The `/26` block provides 62 usable addresses, enough for the current 32 workstations plus planned growth, so dual-stack IPv6 was not needed.

### IEEE 802.1Q trunking
Trunks between network devices preserve VLAN identification, let multiple VLANs share uplinks, and keep logical segmentation intact as the network grows.

---

## Security and Traffic Management

- **VLAN isolation:** Each VLAN is its own Layer 2 broadcast domain (VLAN 10 HR, 20 Accounts, 30 IT, 40 Administration). This limits broadcast traffic and prevents direct Layer 2 communication between departments.
- **Controlled inter-VLAN traffic:** All cross-VLAN communication must pass through `Router0`, a single point where policies such as extended ACLs can be applied.
- **External separation:** The `200.10.10.0/24` network sits behind its own router interface, creating a clear boundary between internal devices and the external network.

---

## Scalability

### IP capacity

| Resource | Quantity |
| -------- | -------: |
| Usable addresses | 62 |
| Default gateway | 1 |
| Workstations | 32 |
| Allocated | 33 |
| Remaining | 29 |
| Spare capacity | ≈ 46.8% |

Spare capacity comfortably exceeds the 20% expansion target.

### Port capacity

Each 24-port access switch uses 8 ports for workstations and 1 for the uplink, leaving 15 ports for additional workstations, wireless access points, or other devices.

---

## Verification and Testing

The topology was built and tested in Cisco Packet Tracer, using PDU Simulation mode to inspect packet forwarding and confirm connectivity.

### Diagnostic commands

| Command | Purpose |
| ------- | ------- |
| `show vlan brief` | Verify VLAN creation and access-port assignments |
| `show interfaces trunk` | Inspect trunk interfaces and allowed VLANs |
| `show ip interface brief` | Check interface status and IP assignments |
| `ping` | Test IP connectivity between devices |

### Test results

| Test | Source → Destination | Expected behavior | Result |
| ---- | -------------------- | ----------------- | ------ |
| Intra-VLAN connectivity | `PC1` (VLAN 10) → `PC3` (VLAN 10) | Direct Layer 2 communication | Successful |
| VLAN isolation | `PC8` (VLAN 20) → `PC1` (VLAN 10) | No direct Layer 2 communication | Isolated |
| Inter-VLAN routing | Hosts in different VLANs via `Router0` | Routed through 802.1Q sub-interfaces | Successful |
| External connectivity | Internal workstation → external web server | Routed via the perimeter router | Tested |

---

## Tools and Technologies

| Tool / Technology | Purpose |
| ----------------- | ------- |
| Cisco Packet Tracer 8.x | Design and simulation |
| Cisco IOS CLI | Router and switch configuration |
| IPv4, CIDR | Addressing and subnetting |
| VLAN, IEEE 802.1Q | Segmentation and trunking |
| Router-on-a-Stick | Inter-VLAN routing |
| ICMP / PDU Simulation | Connectivity testing |

---

## Resources

| Resource | Link |
| -------- | ---- |
| Topology diagram (PDF) | [`diagrams/network-topology-diagram.pdf`](diagrams/network-topology-diagram.pdf) |
| Interactive diagram | [Lucidchart](https://lucid.app/lucidchart/c5288890-36a1-4716-a0f7-dd8edbe65dbb/edit?invitationId=inv_72f0ba73-d0ba-4d74-87cd-8ccdcf888dfe&page=0_0#) |
| Simulation software | [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) |

---

<p align="center">
  <b>Academic Project | CSC 466: Data Communication and Computer Networks Lab</b><br>
  Department of Computer Science and Engineering<br>
  International University of Business Agriculture and Technology (IUBAT)
</p>

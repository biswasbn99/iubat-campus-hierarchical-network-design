# IUBAT Campus Hierarchical Network Design & Simulation

[![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-8.x-1BA0D7?logo=cisco&logoColor=white)](https://www.netacad.com/courses/packet-tracer)
[![Course](https://img.shields.io/badge/Course-CSC%20466%20(CN%20Lab)-006699)](#)
[![Institution](https://img.shields.io/badge/Institution-IUBAT-2E7D32)](#)
[![Topology](https://img.shields.io/badge/Architecture-3--Tier%20Hierarchical%20LAN-orange)](#)

Design, implementation, and simulation of a scalable, secure three-tier hierarchical Local Area Network (LAN) for the **12th Floor of the Main Academic Building at International University of Business Agriculture and Technology (IUBAT)** using **Cisco Packet Tracer**[cite: 1, 6, 10, 14].

Developed as part of **CSC 466: Data Communication and Computer Networks LAB** (Spring 2026) under the supervision of **Mahedi Hasan**, Lecturer, Department of Computer Science and Engineering, IUBAT[cite: 1, 6].

---

## 📋 Table of Contents
- [Project Overview](#-project-overview)
- [Network Architecture & Topology](#-network-architecture--topology)
- [IP Addressing & VLAN Subnetting Plan](#-ip-addressing--vlan-subnetting-plan)
- [Key Engineering & Design Decisions](#-key-engineering--design-decisions)
- [Security & Traffic Management](#-security--traffic-management)
- [Scalability & Future Growth Strategy](#-scalability--future-growth-strategy)
- [Simulation & Verification Results](#-simulation--verification-results)
- [Repository Structure](#-repository-structure)
- [How to Run the Simulation](#-how-to-run-the-simulation)
- [Author](#-author)

---

## 🎯 Project Overview

Modern academic and enterprise environments require deterministic traffic flow, logical departmental isolation, and room for seamless expansion[cite: 1, 10, 12]. This project models a complete physical and logical network infrastructure for IUBAT's 12th floor, bridging theoretical networking concepts—such as CIDR/VLSM subnetting, broadcast domain containment, and IEEE 802.1Q trunking—with hands-on Cisco IOS configuration and Packet Tracer validation[cite: 1, 3, 10, 11].

### Core Objectives
* **Hierarchical Topology Design:** Build a structured Core, Distribution, and Access layer tree architecture supporting 32 end-user workstations across four distinct departmental zones[cite: 10, 11, 14].
* **Logical Segmentation:** Isolate academic and administrative departments into separate broadcast domains using four VLANs (`VLAN 10`, `VLAN 20`, `VLAN 30`, and `VLAN 40`)[cite: 10, 14, 15].
* **Inter-VLAN & Perimeter Routing:** Configure **Router-on-a-Stick** on the perimeter router to manage inter-VLAN policy and external web server access (`200.10.10.0/24`)[cite: 10, 11, 14].
* **Scalability & Reliability:** Engineer IP addressing and switch port capacity to accommodate **at least 20% future device growth** without requiring architectural redesign[cite: 1, 11, 17, 18].

---

## 🏗️ Network Architecture & Topology

The network follows a **three-tier hierarchical tree topology** designed to minimize latency, localize Layer 2 switching, and simplify troubleshooting[cite: 10, 12, 13, 14]:

1. **Perimeter / Routing Layer (`Router0`):**
   * Acts as the gateway between internal VLANs and the external simulated public network (`200.10.10.0/24`)[cite: 10, 11, 14].
   * Configured with **Router-on-a-Stick** using IEEE 802.1Q sub-interfaces over a single physical trunk link to route traffic across departmental VLANs[cite: 10, 14].
2. **Core Layer (`Switch2`):**
   * Serves as the high-speed switching backbone of the 12th floor, aggregating traffic between the perimeter router and the two distribution switches[cite: 10, 14].
3. **Distribution Layer (`Switch3` & `Switch4`):**
   * Bifurcates the 12th floor physically and logically into **West** and **East** zones[cite: 10, 11].
   * Passes tagged VLAN traffic down to access-layer switches over 802.1Q trunk links[cite: 10, 14].
4. **Access Layer (`Switch10`, `Switch20`, `Switch30`, `Switch40`):**
   * Four edge switches located across four lab/departmental zones (`LabEastA`, `LabEastB`, `LabWestA`, `LabWestB`)[cite: 10, 11].
   * Each switch connects **8 workstations** via FastEthernet access ports (`Fa0/1–Fa0/8`), totaling **32 client PCs**, with uplink trunking on `Fa0/9`[cite: 10, 14].

> **Interactive Topology Diagram:** [View Full Architecture on Lucidchart](https://lucid.app/lucidchart/c5288890-36a1-4716-a0f7-dd8edbe65dbb/edit?invitationId=inv_72f0ba73-d0ba-4d74-87cd-8ccdcf888dfe&page=0_0#) | Local copy available at [`diagrams/network-topology-diagram.pdf`](diagrams/network-topology-diagram.pdf)[cite: 2, 5].

---

## 🌐 IP Addressing & VLAN Subnetting Plan

The internal network operates on the private IPv4 address block **`192.168.12.0/26`** with a subnet mask of **`255.255.255.192`** and default gateway **`192.168.12.1`**[cite: 14, 15].

### Subnet Mathematics
$$\text{Total IP Addresses} = 2^{(32 - 26)} = 2^6 = 64$$
$$\text{Usable Host Addresses} = 64 - 2 = 62 \text{ hosts}$$

### Departmental VLAN Allocation Table

| Department | VLAN ID | Access Switch Ports | Subnet Mask | Assigned IP Range | Default Gateway |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Human Resources (HR)** | `VLAN 10` | `Fa0/1 – Fa0/8` | `255.255.255.192` | `192.168.12.2 – 192.168.12.10` | `192.168.12.1` |
| **Accounts Department** | `VLAN 20` | `Fa0/1 – Fa0/8` | `255.255.255.192` | `192.168.12.11 – 192.168.12.18` | `192.168.12.1` |
| **IT Department** | `VLAN 30` | `Fa0/1 – Fa0/8` | `255.255.255.192` | `192.168.12.19 – 192.168.12.26` | `192.168.12.1` |
| **Administration Department** | `VLAN 40` | `Fa0/1 – Fa0/8` | `255.255.255.192` | `192.168.12.27 – 192.168.12.33` | `192.168.12.1` |

* **External Web Server Simulation Network:** `200.10.10.0/24` (connected to an alternate perimeter router interface to test external HTTP/ICMP reachability)[cite: 11].

---

## ⚙️ Key Engineering & Design Decisions

* **Static IPv4 Addressing over DHCP:** Chosen for academic lab workstations to maintain deterministic 1-to-1 MAC-to-IP mapping per physical switch port, eliminate DHCP DORA broadcast overhead during simultaneous lab boot-ups, and enforce predictable Layer 3 Access Control Lists (ACLs)[cite: 11, 12].
* **IPv4-Only Deployment:** Selected over IPv6 or dual-stack configurations because a `/26` IPv4 block comfortably supports all 32 endpoints plus expansion headroom while avoiding dual-stack complexity on existing lab hardware[cite: 15].
* **IEEE 802.1Q Trunking:** Configured across all uplinks between Access, Distribution, Core switches, and the Perimeter Router (`VLANs 10, 20, 30, 40`) to preserve VLAN tagging without packet loss[cite: 10, 14].

---

## 🔒 Security & Traffic Management

* **Broadcast Containment & Departmental Isolation:** Each VLAN forms an independent broadcast domain, preventing ARP storms and unauthorized Layer 2 snooping across departments[cite: 11, 15].
* **Controlled Inter-VLAN Communication:** Devices in different VLANs cannot communicate directly at Layer 2; all cross-departmental traffic must traverse `Router0`, enabling centralized policy enforcement and extended ACL filtering[cite: 3, 15].
* **Dedicated External Server Zone:** Public-facing web server traffic (`200.10.10.0/24`) is isolated on a separate router interface so internal lab hosts remain shielded from direct external exposure[cite: 10, 11].

---

## 📈 Scalability & Future Growth Strategy

The architecture exceeds the **20% future expansion requirement** at both the addressing and hardware layers[cite: 11, 17]:
* **IP Address Headroom:** Out of **62 usable host IPs** in `192.168.12.0/26`, 33 addresses (1 gateway + 32 workstations) are currently allocated, leaving **29 unallocated host IPs (~46.8% spare IP capacity)** ready for immediate onboarding without re-subnetting[cite: 10, 14, 15, 17].
* **Hardware & Port Headroom:** Each 24-port Cisco switch uses 8 access ports and 1–2 trunk ports, leaving over 60% of physical FastEthernet ports available for additional PCs, access points, or extra access-layer switches[cite: 14, 17, 18].
* **Diagnostic & Monitoring Commands:** Verified operational health using standard Cisco IOS CLI diagnostics:
  * `show vlan brief` — Verify VLAN creation and port assignments[cite: 17].
  * `show interfaces trunk` — Confirm 802.1Q trunk encapsulation and allowed VLAN lists[cite: 17].
  * `show ip interface brief` — Validate sub-interface status and IP bindings[cite: 17].
  * `ping` / PDU Simulation — Test end-to-end ICMP reachability[cite: 16, 17].

---

## 🧪 Simulation & Verification Results

The network was built and stress-tested in **Cisco Packet Tracer** using PDU packet-tracing scenarios[cite: 16, 17]:

| Test Case | Source $\rightarrow$ Destination | Expected Behavior | Simulation Result |
| :--- | :--- | :--- | :---: |
| **1. Intra-VLAN Connectivity** | `PC1` (`VLAN 10`) $\rightarrow$ `PC3` (`VLAN 10`) | Direct Layer 2 switching via CAM table | ✅ **Successful** (`0.000s`)[cite: 13, 17] |
| **2. VLAN Isolation (Pre-Routing)** | `PC8` (`VLAN 20`) $\rightarrow$ `PC1` (`VLAN 10`) | Blocked at Layer 2 across separate VLANs | ✅ **Isolated / Failed**[cite: 15, 17] |
| **3. Inter-VLAN Routing** | Cross-VLAN traffic via `Router0` | Routed via 802.1Q Router-on-a-Stick sub-interfaces | ✅ **Successful**[cite: 14, 18] |

---
layout: page
title: Purple Team Homelab (purplelab.local)
description: End-to-end Dell R740 Proxmox VE, OPNsense multi-VLAN, Active Directory, and Wazuh SIEM + Sysmon64 lab
importance: 1
category: work
---

A self-hosted **Purple Team Homelab** built on enterprise server hardware to simulate realistic corporate Active Directory environments, practice red-team adversary emulation, and engineer blue-team detection pipelines with **Wazuh SIEM** and **Sysmon64**.

---

## 1. Lab Inventory

| ID / Host | Role | OS / Platform | Management / Lab IP | Notes |
| --- | --- | --- | --- | --- |
| `logic` | Hypervisor Host | Proxmox VE `9.3.1` | `192.168.68.120` | Dell PowerEdge R740 bare-metal host |
| `100 OPNsense` | Perimeter & Inter-VLAN Firewall | OPNsense `26.7.11p1` | `192.168.68.173` | Multi-VLAN router, Dnsmasq DHCP/DNS, firewalling |
| `101 Kali` | Red Team / Attack Box | Kali Linux | `10.10.20.10` (VLAN 20) | Adversary emulation, `xrdp` enabled |
| `102 wazuh-siem` | Blue Team SIEM & Manager | Ubuntu + Wazuh `4.14.11` | `10.10.50.10` (VLAN 50) | All-in-One Wazuh Indexer, Server & Dashboard |
| `103 AD-DC01` | Domain Controller & DNS | Windows Server | `10.10.30.10` (VLAN 30) | `purplelab.local` AD DS, DNS, GPOs |
| `104 Win11-WS01-Admin` | Admin Workstation | Windows 11 | `10.10.40.10` (VLAN 40) | Domain-joined, Sysmon64 + Wazuh Agent |
| `105 Win11-WS02` | Standard Workstation | Windows 11 | `10.10.40.11` (VLAN 40) | Domain-joined, Sysmon64 + Wazuh Agent |

*All VMs are baselined with `clean-purple-lab-ready` snapshots for rapid reset between attack/defense exercises.*

---

## 2. Hardware & Proxmox VE `9.3.1`

- **Server:** Dell PowerEdge R740
- **CPU:** `2× Intel Xeon Silver 4210R`
- **Memory:** `96 GB` ECC RDIMM
- **Storage:** `PERC H730P` hardware RAID 10
- **Virtual Bridges:** `vmbr0`–`vmbr3` separating WAN/management, trunked lab VLANs, and isolated segments
- **Routing:** Policy-Based Routing (`table 100 mgmt`) on Proxmox to keep management traffic isolated from lab data-plane routing

---

## 3. OPNsense `26.7.11p1` Segmentation

- **VLAN Architecture:** Segmented lab across **VLANs `10`–`90`** (Management, Attack/Kali, Core AD/Servers, Workstations, SIEM/SOC, DMZ/Sandbox).
- **DNS & DHCP:** `Dnsmasq` configured with **`VLAN40` DHCP Option `6` = `10.10.30.10`** so Windows endpoints resolve `purplelab.local` directly via `AD-DC01`.
- **Floating Rules:**
  - `DNS_NTP`: Controlled DNS/NTP access across authorized lab segments.
  - `Block PROD_NETS`: Strict egress/lateral-movement block preventing lab VMs from reaching production/home networks.
- **Per-VLAN Isolation & Performance:** Explicit per-VLAN firewall rulesets; **VirtIO hardware offloads disabled** in OPNsense to prevent packet-checksum/TSO issues on virtualized NICs.

---

## 4. Active Directory & Endpoints

- **Domain:** `purplelab.local` hosted on `103 AD-DC01`.
- **Group Policy:** `PurpleLab-Audit-GPO` enforcing granular Windows Event Log auditing (process creation, PowerShell script block logging, logon/logoff, Kerberos/NTLM events).
- **Endpoints:** `104 Win11-WS01-Admin` and `105 Win11-WS02` domain-joined with Sysmon64 and Wazuh agents.
- **Attack Platform:** `101 Kali` on VLAN 20 with `xrdp` configured for GUI/CLI adversary emulation.
- **Snapshots:** `clean-purple-lab-ready` snapshots across all lab VMs.

---

## 5. Blue Team Telemetry & Detection Tuning

- **SIEM:** `Wazuh 4.14.11` All-in-One deployment on `102 wazuh-siem`.
- **Endpoint Telemetry:** `Sysmon64` deployed with the **SwiftOnSecurity** configuration, streaming high-fidelity process, network, and registry events to Wazuh.
- **Detection Tuning:** Custom local rule **`100100`** (`level="0"`) implemented to suppress noisy false-positive alerts for rule **`92213`**, keeping the SOC dashboard focused on actionable adversary activity.

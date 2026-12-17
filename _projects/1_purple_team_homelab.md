---
layout: page
title: Purple Team Homelab Architecture
description: Bare-metal Dell R740 & Proxmox VE 9.3.1 enterprise security lab with OPNsense, Active Directory, Wazuh SIEM, and Kali Linux
importance: 1
category: work
---

## Overview

A production-grade, bare-metal **Purple Team Homelab** engineered for adversary emulation, detection engineering, and enterprise infrastructure testing.

## Hardware & Virtualization Platform

- **Server:** Dell PowerEdge R740 (`2× Xeon Silver 4210R`, `96 GB` RDIMM, `PERC H730P` RAID 10)
- **Hypervisor:** Proxmox VE `9.3.1`
- **Network Segmentation:** OPNsense `26.7.11p1` virtualized firewall/router

## Core Lab Systems

- **`AD-DC01` (Windows Server 2022):** Primary Domain Controller for `purplelab.local`
- **`Win11-WS01-Admin` & `Win11-WS02`:** Domain-joined Windows 11 endpoints instrumented with Sysmon64 and audit GPOs
- **`Wazuh-SIEM`:** Wazuh `4.14.11` All-in-One SIEM collecting Windows Event Logs, Sysmon telemetry, and firewall logs
- **`Kali`:** Segmented Kali Linux workstation (`VLAN 60`) for red-team/adversary emulation and purple-team validation

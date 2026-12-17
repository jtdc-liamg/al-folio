---
layout: page
title: OPNsense Multi-VLAN Segmentation & PBR
description: Network architecture with Proxmox bridges vmbr0-vmbr3, table mgmt PBR, VLANs 10-90, Dnsmasq + Option 6, and floating/per-VLAN firewall rules
importance: 2
category: work
---

## Overview

A zero-trust, multi-VLAN network architecture separating management, Active Directory, SIEM, adversary emulation, and production networks.

## Proxmox Bridges & Policy-Based Routing

- **Physical Bridges (`vmbr0`–`vmbr3`):** Dedicated NICs separating management, WAN, LAN trunking, and isolated lab traffic
- **Management PBR (`table mgmt`):** Policy-based routing ensures Proxmox management traffic remains reachable via its dedicated gateway without asymmetric routing

## VLAN Segmentation & DHCP

- **VLANs `10–90`:** Granularly segmented zones for Management, Core AD/Servers, Endpoints, SIEM, Kali (`VLAN 60`), and DMZ/Lab
- **Dnsmasq + Option `6`:** Custom DHCP Option `6` injects the Active Directory DNS server (`AD-DC01`) for domain-joined subnets while keeping other VLANs isolated

## Firewall & Isolation Rules

- **Floating Rules:** `DNS_NTP` allow rules and `Block PROD_NETS` to prevent lateral movement from lab VLANs into production networks
- **Per-VLAN Rules:** Least-privilege inter-VLAN access policies tailored to each segment's operational role

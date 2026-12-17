---
layout: page
title: Production Infrastructure Recovery & Hardening
description: LVM storage expansion (100 GiB to 2.9 TiB), iSCSI cleanup, Apache Guacamole + TOTP recovery, and Kali xrdp setup
importance: 4
category: work
---

## Overview

End-to-end infrastructure recovery, storage scaling, and remote access hardening across the Proxmox VE homelab environment.

## Storage & Hypervisor Recovery

- **LVM Expansion:** Safely expanded Proxmox root/thin-pool LVM storage from `100 GiB` to `2.9 TiB` without data loss
- **iSCSI Cleanup:** Removed stale iSCSI targets and multipath remnants to restore clean storage subsystem health

## Remote Access & Bastion Hardening

- **Apache Guacamole + TOTP Recovery:** Restored clientless HTML5 bastion access with TOTP multi-factor authentication
- **Kali `xrdp` Integration:** Configured and hardened `xrdp` on the segmented Kali Linux (`VLAN 60`) workstation for reliable remote desktop sessions

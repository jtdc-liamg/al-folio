---
layout: about
title: about
permalink: /
subtitle: Cybersecurity & Infrastructure · Blue / Red / Purple Team

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Purple Team Homelab</p>
    <p>Infrastructure & Security Engineering</p>

selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I am **Jerry Delacruz**, a cybersecurity and infrastructure engineer focused on **Blue, Red, and Purple Team** operations, enterprise virtualization, and network segmentation.

My primary engineering lab runs on a bare-metal **Dell PowerEdge R740** (`2× Xeon Silver 4210R`, `96 GB` RDIMM, `PERC H730P` RAID 10) running **Proxmox VE 9.3.1** with four physical NIC bridges and policy-based management routing (`table mgmt`). Inside the lab, **OPNsense 26.7.11p1** enforces multi-VLAN segmentation across `VLANs 10–90` with `Dnsmasq` DHCP (including Option `6` DNS injection for domain-joined clients) and strict floating/per-VLAN isolation rules.

On the Windows and detection engineering side, I built and administer an **Active Directory** forest (`purplelab.local` on Windows Server `2022` `AD-DC01`) with Windows `11` endpoints (`Win11-WS01-Admin`, `Win11-WS02`) instrumented via **`PurpleLab-Audit-GPO`** (PowerShell Script Block & Module logging, `4688` command-line auditing) and **Sysmon64** (`SwiftOnSecurity`). Telemetry streams into a **Wazuh 4.14.11** All-in-One SIEM (`wazuh-siem`), where I write and tune custom detection rules (such as scoping out `msedge.exe` Temp DLL unpack false positives on rule `92213`), alongside a segmented **Kali Linux** (`VLAN 60`) workstation for adversary emulation and purple-team validation.

---
layout: page
title: Wazuh SIEM & Sysmon64 Detection Engineering
description: Wazuh 4.14.11 All-in-One SIEM with Sysmon64, PurpleLab-Audit-GPO, and custom rule 100100 false-positive tuning
importance: 3
category: work
---

## Overview

Centralized endpoint telemetry and detection engineering pipeline built on **Wazuh 4.14.11** and **Sysmon64** (`SwiftOnSecurity` configuration) across the `purplelab.local` Active Directory domain.

## Telemetry & Auditing (`PurpleLab-Audit-GPO`)

- **Windows Event Auditing:** Event ID `4688` process creation with full command-line logging
- **PowerShell Visibility:** Script Block Logging (`4104`) and Module Logging enabled domain-wide
- **Sysmon64:** Process creation (`Event 1`), network connections (`Event 3`), file creation (`Event 11`), and registry modifications

## Detection Tuning (Rule `100100`)

- **Challenge:** High-volume false positives on Wazuh rule `92213` triggered by legitimate Microsoft Edge (`msedge.exe`) temporary DLL unpacking
- **Solution:** Authored custom child rule `100100` to scope out verified `msedge.exe` Temp DLL unpack events while preserving alerting for suspicious binary drops

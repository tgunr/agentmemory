---
type: FileRead
title: Read BMC/IPMI Out-of-Band Access Guide
description: Reviewing procedures for host administration and recovery
resource: agentmemory://observation/obs_mvsb4flx_78008038b95d
tags: ["BMC", "IPMI", "KCS (Keyboard Controller Style)", "out-of-band management", "NCSI/shared-LAN", "ipmitool", "fileread"]
timestamp: 2026-10-28T16:06:38.082501+00:00
source: agentmemory
session_id: local-03df3b8fbea0cd363df33aa504e53e0f929b740c314800b2ba1abab0d9be7856
importance: 5
confidence: 1
---
# Summary

The agent retrieved a reference document outlining how to manage BMC/IPMI interfaces for Proxmox host administration. This document provides critical commands for identifying hardware, auditing security, configuring network settings, and recovering access via in-band KCS when out-of-band credentials are lost.

## Facts
- KCS (Keyboard Controller Style) allows in-band BMC control from the host as root without needing existing credentials.
- `ipmitool user list 1` can be used to identify administrative usernames for audit/reset purposes.
- BMC might use NCSI/shared-LAN, meaning the BMC MAC shares a physical port with a host NIC.
- DHCP for BMC addresses is considered an operational hazard; static IPs or reservations are recommended.
- If credentials are lost, `ipmitool user set password <id>` (without a password argument) allows interactive reset via KCS.

## Concepts
- BMC
- IPMI
- KCS (Keyboard Controller Style)
- out-of-band management
- NCSI/shared-LAN
- ipmitool

## Files
- `references/bmc-out-of-band-access.md`

_Importance: 5 · Confidence: 1_

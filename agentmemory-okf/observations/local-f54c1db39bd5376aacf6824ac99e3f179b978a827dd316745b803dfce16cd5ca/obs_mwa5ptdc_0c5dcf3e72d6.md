---
type: CommandRun
title: Remote Samba configuration and status inspection via SSH
description: ssh root@10.1.2.1 testparm smbstatus smbd -V uptime
resource: agentmemory://observation/obs_mwa5ptdc_0c5dcf3e72d6
tags: ["Samba configuration", "testparm", "smbstatus", "SMB3 protocol", "fruit VFS macOS", "commandrun"]
timestamp: 2026-11-10T03:55:09.165549+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

An SSH command to root@10.1.2.1 dumped the effective [AI] share parameters, notable global Samba settings, active smbstatus sessions, version, and uptime. The [AI] share at /beta/ai is writable with macOS fruit VFS options enabled, and three SMB3_11 sessions from user davec are currently active. The command completed successfully with exit code 0.

## Facts
- Ran ssh -o BatchMode=yes root@10.1.2.1 to inspect Samba config and status; exit code 0
- Samba version 4.22.11-Debian-4.22.11+dfsg-0+deb13u1 on the remote host
- [AI] share path is /beta/ai, read only = No, spotlight = Yes, with fruit: macOS compatibility options enabled
- Global vfs objects = catia fruit streams_xattr; server min protocol = SMB2
- smbstatus shows 3 active SMB3_11 sessions for user davec from 10.1.2.7 and 192.168.88.128 with partial AES-128-GMAC signing
- Host uptime: 3 days, 14:21; load average 2.62, 2.12, 2.12

## Concepts
- Samba configuration
- testparm
- smbstatus
- SMB3 protocol
- fruit VFS macOS

## Files
- `/beta/ai`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Remote Samba hide-dot-files config check via SSH
description: SSH to root@10.1.2.1; testparm and file metadata inspected
resource: agentmemory://observation/obs_mw7xsvqw_717dc242ee67
tags: ["Samba configuration", "hide dot files", "testparm", "SMB2", "mDNS / Bonjour discovery", "commandrun"]
timestamp: 2026-11-08T14:38:02.929354+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 4
confidence: 1
---
# Summary

An SSH command to root@10.1.2.1 queried Samba's effective configuration via testparm and found hide dot files enabled while hide special files and hide unreadable are disabled. smb.conf was last changed on 2026-11-06 and no backups reference hide dot. A changelog file records prior protocol, signing, and discovery-related changes.

## Facts
- hide dot files = Yes
- hide special files = No
- hide unreadable = No
- /etc/samba/smb.conf last modified 2026-11-06 10:19, size 6358 bytes
- No backup files under /etc/samba/smb.conf* mention "hide dot"
- /etc/samba/SAMBA_CONFIG_CHANGES.md documents SMB2 enforcement, signing, server string changes
- NetBIOS name: SAMBA; mDNS advertises as pve.local; addresses smb://SAMBA or smb://pve.local

## Concepts
- Samba configuration
- hide dot files
- testparm
- SMB2
- mDNS / Bonjour discovery

## Files
- `/etc/samba/smb.conf`
- `/etc/samba/SAMBA_CONFIG_CHANGES.md`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Inspect Samba shares and authentication logs
description: Remote execution via SSH on pve.root
resource: agentmemory://observation/obs_mxlwgb4f_afb0dd1c921c
tags: ["Samba configuration", "SMB authentication", "NT_STATUS_WRONG_PASSWORD", "smb.conf", "pdbedit", "commandrun"]
timestamp: 2026-12-13T13:48:45.519904+00:00
source: agentmemory
session_id: 20261213_073925_1146c6
importance: 5
confidence: 1
---
# Summary

The command inspected the Samba configuration, user list, and recent authentication logs on the Proxmox host. It confirmed the presence of an 'AI' share and identified recent 'NT_STATUS_WRONG_PASSWORD' errors for the user 'davec'.

## Facts
- Samba share '[AI]' exists at line 291 of /etc/samba/smb.conf
- Users identified: root, davec
- Authentication failure detected: user [davec] failed with NT_STATUS_WRONG_PASSWORD from IP 10.1.1.1
- Samba logs show multiple client connection attempts from various 10.1.x.x IPs

## Concepts
- Samba configuration
- SMB authentication
- NT_STATUS_WRONG_PASSWORD
- smb.conf
- pdbedit

## Files
- `/etc/samba/smb.conf`
- `/var/log/samba/log.*`

_Importance: 5 · Confidence: 1_

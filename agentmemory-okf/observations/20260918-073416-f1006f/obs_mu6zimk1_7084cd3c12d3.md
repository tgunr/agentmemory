---
type: CommandRun
title: Inspected Samba [AI] share and directories on pve.local
description: SSH command run as davec@pve.local with batch mode and 10s connect timeout
resource: agentmemory://observation/obs_mu6zimk1_7084cd3c12d3
tags: ["Samba SMB share configuration", "SSH remote command execution", "macOS compatibility VFS objects", "commandrun"]
timestamp: 2026-09-18T13:18:52.845124+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 4
confidence: 1
---
# Summary

A remote SSH inspection on pve.local checked Samba's [AI] share and two local directories. The share is configured for broad Mac/SMB compatibility and guest access, while /home/davec/ai appears empty. This establishes the current share layout and path for further work.

## Facts
- Remote Samba config /etc/samba/smb.conf has an [AI] share at lines 241-259.
- The [AI] share has comment 'AI Volume (from /Volumes/AI)', path /beta/ai, writable yes, browseable yes, spotlight yes, ea support yes, and guest ok yes.
- Share uses create mask and directory mask 0777, force create mode and force directory mode 0777, inherit permissions yes, and inherit acls yes.
- Share uses VFS objects catia fruit streams_xattr, with fruit:aapl yes, fruit:model MacSamba, fruit:metadata stream, and fruit:veto_appledouble no.
- /mnt/mini exists and contains directories alpha and Users; no findmnt output was shown for /mnt/mini.
- /home/davec/ai exists and appears empty, with only . and .. entries.
- The SSH command completed with exit code 0.

## Concepts
- Samba SMB share configuration
- SSH remote command execution
- macOS compatibility VFS objects

## Files
- `/etc/samba/smb.conf`
- `/mnt/mini`
- `/home/davec/ai`

_Importance: 4 · Confidence: 1_

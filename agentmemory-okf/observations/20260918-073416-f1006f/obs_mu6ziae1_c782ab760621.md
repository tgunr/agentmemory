---
type: CommandRun
title: SAMBA share discovery and AM service probe on mini
description: Network diagnostics for AI share and local AM service on port 3111
resource: agentmemory://observation/obs_mu6ziae1_c782ab760621
tags: ["SMB/CIFS shares", "smbfs mount", "/etc/hosts name resolution", "localhost TCP service probe", "commandrun"]
timestamp: 2026-09-18T13:18:37.076754+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

Ran network diagnostics to identify the SAMBA host serving the AI share and check the local AM service. Confirmed SAMBA resolves to 10.1.2.1 via /etc/hosts, the AI share is exported and mounted at /Volumes/ai over smbfs, and a local process named iii listens on port 3111 but responds with HTTP 404 to root requests.

## Facts
- dscacheutil resolves SAMBA to 10.1.2.1
- smbutil view lists 13 shares on //davec@SAMBA, including AI (AI Volume from /Volumes/AI)
- /Volumes/ai is mounted via smbfs from //davec@SAMBA/ai
- /etc/hosts maps 10.1.2.1 to pve.local, pve.root, and SAMBA
- Process iii (PID 37424, user davec) listens on TCP 127.0.0.1:3111
- curl to http://127.0.0.1:3111/ returns HTTP 404

## Concepts
- SMB/CIFS shares
- smbfs mount
- /etc/hosts name resolution
- localhost TCP service probe

## Files
- `/etc/hosts`

_Importance: 5 · Confidence: 1_

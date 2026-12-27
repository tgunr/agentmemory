---
type: CommandRun
title: SSH grep Samba [design] share config on 10.1.2.1
description: Inspected /etc/samba/smb.conf [design] section on remote host
resource: agentmemory://observation/obs_mw6mp3il_9ffd16cc6608
tags: ["Samba configuration", "network share", "smb.conf", "commandrun"]
timestamp: 2026-11-07T16:39:24.426386+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 4
confidence: 1
---
# Summary

Ran an SSH command to retrieve the [design] share definition from the Samba config on remote host 10.1.2.1. The share maps to /beta/design with broad permissions (0777 masks) and forces ownership to user/group davec, allowing guest access.

## Facts
- Remote host: root@10.1.2.1, config file /etc/samba/smb.conf
- Share name: [design], path: /beta/design
- writable = yes, browseable = yes, guest ok = yes
- force user = davec, force group = davec
- create mask = 0777, directory mask = 0777, force create mode = 0777, force directory mode = 0777
- inherit permissions = yes, inherit acls = yes
- spotlight = yes is commented out

## Concepts
- Samba configuration
- network share
- smb.conf

## Files
- `/etc/samba/smb.conf`

_Importance: 4 · Confidence: 1_

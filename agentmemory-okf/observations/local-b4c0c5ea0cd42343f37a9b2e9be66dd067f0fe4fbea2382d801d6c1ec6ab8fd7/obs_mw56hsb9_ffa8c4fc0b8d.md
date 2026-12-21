---
type: CommandRun
title: SSH health check of Proxmox host 10.1.2.1: Samba and VM/CT inventory
description: Verified host identity, smbd listeners, and running VMs/containers on the PVE node
resource: agentmemory://observation/obs_mw56hsb9_ffa8c4fc0b8d
tags: ["Proxmox VE", "SSH BatchMode remote diagnostics", "Samba smbd listener check", "ss -lntp port inspection", "qm list", "pct list", "systemctl is-active", "VM inventory", "commandrun"]
timestamp: 2026-11-06T16:18:03.282151+00:00
source: agentmemory
session_id: local-b4c0c5ea0cd42343f37a9b2e9be66dd067f0fe4fbea2382d801d6c1ec6ab8fd7
importance: 5
confidence: 1
---
# Summary

Ran three read-only SSH diagnostics against the Proxmox host at 10.1.2.1 to confirm host health, Samba status, and VM/container inventory. smbd is active and listening on 10.1.1.1 and localhost ports 139/445 via smbd and a smbd-scavenger process. The node currently runs only the VOIP VM (100); the remaining macOS, Debian, Kali, and Proxmox guest VMs are stopped, and no LXC containers are defined.

## Facts
- SSH to root@10.1.2.1 succeeded via BatchMode; hostname is "pve", uptime 2:44, 4 users, load average 0.70, 1.11, 1.45
- systemctl is-active smbd returned "active"
- SMB listeners: 10.1.1.1:139 and 10.1.1.1:445 plus 127.0.0.1:139 and 127.0.0.1:445, served by smbd (pid 9953) and smbd-scavenger (pid 396575), each with 50-slot backlog
- Note the bind address is 10.1.1.1 while SSH target is 10.1.2.1 (different interface/subnet)
- pct list returned no containers (no output before qm list header)
- Only VM 100 "VOIP" is running (4096 MB RAM, 32.00 GB bootdisk, PID 11916)
- Stopped VMs: 106 mojave, 107 Xcode10, 108 HACK-HIGHSIERRA, 109 10.14-MOJAVE, 110 10.15-CATALINA, 111 11.7-BIG-SUR, 116 deb9, 117 debian9 (each 8192 MB, 32 GB), 1010 kali (8192 MB, 32 GB)
- Stopped large VMs: 112 prox8 and 115 prox7 (65536 MB RAM, 132.00 GB bootdisks)
- Command exited 0, duration 3.71s, 3 tool calls, no stdout truncation

## Concepts
- Proxmox VE
- SSH BatchMode remote diagnostics
- Samba smbd listener check
- ss -lntp port inspection
- qm list
- pct list
- systemctl is-active
- VM inventory
- SMB port 445/139
- 远程主机健康检查

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: SSH connectivity check to Proxmox VE hosts
description: Tested root@10.1.2.1 (failed) and pve.local as davec (succeeded)
resource: agentmemory://observation/obs_mw4zxa6i_cb579e780d11
tags: ["SSH authentication", "Proxmox VE", "passwordless sudo", "commandrun"]
timestamp: 2026-11-06T13:14:08.965376+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 4
confidence: 1
---
# Summary

Ran a dual-SSH connectivity test against two Proxmox VE host addresses. Direct root SSH to 10.1.2.1 was rejected due to key/password auth failure, while pve.local (user davec) accepted the connection, reported a 23-minute uptime with elevated load averages, and confirmed passwordless sudo access.

## Facts
- SSH to root@10.1.2.1 with key ~/.ssh/id_rsa.pve.root failed: Permission denied (publickey,password)
- SSH to pve.local as user davec succeeded
- pve.local uptime: 07:14:08 up 23 min, 3 users, load average: 2.20, 3.81, 5.32
- Passwordless sudo works for davec on pve.local (sudo -n true returned sudo-ok)

## Concepts
- SSH authentication
- Proxmox VE
- passwordless sudo

## Files
- `~/.ssh/id_rsa.pve.root`

_Importance: 4 · Confidence: 1_

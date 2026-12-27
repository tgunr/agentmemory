---
type: CommandRun
title: Start and verify Proxmox VE services on pve.local
description: SSH to pve.local; start PVE services via systemctl and check status
resource: agentmemory://observation/obs_mw502ntx_23f691ed41c4
tags: ["systemctl service management", "Proxmox VE", "SSH remote command execution", "commandrun"]
timestamp: 2026-11-06T13:18:19.936292+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

Started Proxmox VE services via SSH on pve.local and verified their status after a 12-second wait. All services are active except pve-guests, which remains inactive because it is a dependency-only unit that refuses manual start/stop. No failed units were detected.

## Facts
- Executed SSH command on pve.local to start pve-firewall, pvestatd, pvescheduler, pveproxy, pve-ha-crm, pve-ha-lrm, pve-guests with --no-block
- pve-guests.service refused manual start: "Operation refused, unit may be requested by dependency only"
- Service statuses after wait: pve-cluster active, pve-firewall active, pvestatd active, pvescheduler active, pveproxy active, pve-ha-crm active, pve-ha-lrm active, pve-guests inactive, mariadb active
- No failed units reported by systemctl list-units --failed
- Command exit code: 0, no error

## Concepts
- systemctl service management
- Proxmox VE
- SSH remote command execution

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: ZFS pool and disk usage check on pve.root
description: SSH command executed on remote Proxmox host to check ZFS datasets and root filesystem usage
resource: agentmemory://observation/obs_mxz1irqd_d92fa21fcd77
tags: ["ZFS", "disk monitoring", "SSH remote execution", "Proxmox VE", "commandrun"]
timestamp: 2026-12-22T18:31:38.725809+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 3
confidence: 1
---
# Summary

An SSH command was executed on pve.root to query ZFS pool and dataset usage plus root filesystem disk space. The command completed successfully with exit code 0, showing rpool has 1.58T available with rpool/ROOT/pve-1 using 959G, and the root filesystem is at 8% capacity with 1.6T free.

## Facts
- Command: timeout 20 ssh -o ConnectTimeout=8 pve.root 'zfs list -H -o name,used,avail,refer rpool/ROOT/pve-1 rpool 2>/dev/null; df -h / | tail -1'
- Exit code: 0, duration: 826ms, status: ok
- rpool: 1.06T used, 1.58T available, 104K referenced
- rpool/ROOT/pve-1: 959G used, 1.58T available, 138G referenced
- Root filesystem (/): 1.8T total, 138G used, 1.6T available, 8% utilization
- task_id: 20260928_073419_a59040

## Concepts
- ZFS
- disk monitoring
- SSH remote execution
- Proxmox VE

_Importance: 3 · Confidence: 1_

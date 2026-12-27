---
type: CommandRun
title: Stopped pve-cluster and cleaned pmxcfs mounts on pve.local
description: SSH command to recover stray pmxcfs processes and unmount /etc/pve
resource: agentmemory://observation/obs_mw501pbc_04efec79a349
tags: ["Proxmox VE cluster recovery", "pmxcfs process management", "/etc/pve mount unmount", "config.db SQLite WAL", "commandrun"]
timestamp: 2026-11-06T13:17:35.201368+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 6
confidence: 1
---
# Summary

An SSH command was run on pve.local to address stray pmxcfs processes and a mounted /etc/pve filesystem. The command stopped the pve-cluster service, killed remaining pmxcfs processes with SIGKILL, lazily unmounted /etc/pve, and verified the mount count dropped to 0. It then listed the PVE cluster directory showing config.db and its SQLite WAL/SHM files, indicating cluster configuration state was left intact for inspection or recovery.

## Facts
- Host: pve.local accessed via SSH
- Two stray pmxcfs processes found: PID 101007 (/usr/bin/pmxcfs -l) and PID 105071 (/usr/bin/pmxcfs)
- pve-cluster service was stopped via systemctl
- /etc/pve was lazily unmounted; post-unmount mount count returned 0
- /var/lib/pve-cluster/ contains config.db (69632 bytes), config.db-shm (32768 bytes), config.db-wal (288432 bytes)
- Command exit code: 0; auto-approved due to service stop/restart flag

## Concepts
- Proxmox VE cluster recovery
- pmxcfs process management
- /etc/pve mount unmount
- config.db SQLite WAL

## Files
- `/var/lib/pve-cluster/config.db`
- `/etc/pve`

_Importance: 6 · Confidence: 1_

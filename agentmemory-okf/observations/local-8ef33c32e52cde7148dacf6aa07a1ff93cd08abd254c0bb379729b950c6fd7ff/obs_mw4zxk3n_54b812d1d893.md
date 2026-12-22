---
type: CommandRun
title: Proxmox VE host health check via SSH on pve.local
description: Remote diagnostics of storage, services, and networking on PVE node
resource: agentmemory://observation/obs_mw4zxk3n_54b812d1d893
tags: ["Proxmox VE", "ZFS storage pools", "systemd failed units", "network bridge vmbr0", "default route", "PVE cluster services", "commandrun"]
timestamp: 2026-11-06T13:14:21.822227+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 7
confidence: 1
---
# Summary

An SSH-based health check was executed against the Proxmox VE node pve.local to inspect SSH keys, root dataset, ZFS pool health, failed systemd services, and network status. All ZFS pools are healthy, but the host is in a degraded state: multiple core PVE services (cluster, firewall, HA, guests, scheduler, statd) have failed, eno1 is down, and there is no default route, indicating a likely networking or cluster infrastructure outage.

## Facts
- SSH target: pve.local; command ran with sudo and was auto-approved despite privilege escalation flag
- /root/.ssh/authorized_keys is a symlink to /etc/pve/priv/authorized_keys (also .1 variant)
- /root mount source is ZFS dataset rpool/root
- ZFS pools all ONLINE: alpha, beta, dpool, home, rpool, tank, tmpool
- Failed systemd units: ifupdown2-pre, pve-cluster, pve-firewall, pve-guests, pve-ha-crm, pve-ha-lrm, pvescheduler, pvestatd
- Network: eno1 DOWN, vmbr0 UNKNOWN with 10.1.1.1/24, NO DEFAULT ROUTE detected

## Concepts
- Proxmox VE
- ZFS storage pools
- systemd failed units
- network bridge vmbr0
- default route
- PVE cluster services

## Files
- `/root/.ssh/authorized_keys`
- `/etc/pve/priv/authorized_keys`

_Importance: 7 · Confidence: 1_

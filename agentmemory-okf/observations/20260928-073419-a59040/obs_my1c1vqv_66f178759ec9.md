---
type: CommandRun
title: SSH check of sanoid template_daily and ZFS daily snapshots
description: Ran remote command on pve.root to inspect backup config and snapshots
resource: agentmemory://observation/obs_my1c1vqv_66f178759ec9
tags: ["Sanoid configuration", "ZFS snapshots", "Proxmox backup automation", "commandrun"]
timestamp: 2026-12-24T09:01:58.903953+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

A terminal command was run over SSH to pve.root to read the [template_daily] section of /etc/sanoid/sanoid.conf and list recent daily ZFS snapshots on tank/alpha/data. The command completed successfully, confirming the snapshot retention policy and existing automated snapshots for the dataset.

## Facts
- Executed SSH command on pve.root via terminal tool; status ok, exit code 0
- Sanoid [template_daily] config: daily=30, monthly=3, yearly=1, autosnap=yes, autoprune=yes
- ZFS daily snapshots on tank/alpha/data include 2026-05-31, 2026-11-03, and 2026-11-04 autosnap entries
- Task ID: 20260928_073419_a59040

## Concepts
- Sanoid configuration
- ZFS snapshots
- Proxmox backup automation

## Files
- `/etc/sanoid/sanoid.conf`
- `tank/alpha/data`

_Importance: 5 · Confidence: 1_

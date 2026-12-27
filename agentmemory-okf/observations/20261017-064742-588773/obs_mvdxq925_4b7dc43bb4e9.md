---
type: CommandRun
title: Check running syncoid replication processes on pve.root
description: SSH command listing active syncoid-runner and syncoid processes
resource: agentmemory://observation/obs_mvdxq925_4b7dc43bb4e9
tags: ["syncoid ZFS replication", "Proxmox VE process monitoring", "commandrun"]
timestamp: 2026-10-18T14:42:54.937163+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

An SSH command was run against pve.root to check for active syncoid replication processes. Four processes were found: two syncoid-runner wrapper processes and two perl syncoid processes actively replicating the beta/ai dataset to tank/beta/ai. This confirms ongoing ZFS replication work on the Proxmox VE host.

## Facts
- Command executed: ssh pve.root 'ps aux | grep -iE "syncoid-runner|/usr/local/bin/syncoid" | grep -v grep | awk "{print $2}" | head -20'
- Exit code: 0, no errors
- 4 processes found: 2 python3 /usr/local/bin/syncoid-runner (PIDs 2650671, 3033882) and 2 perl /usr/local/bin/syncoid --no-privilege-elevation --recursive beta/ai tank/beta/ai (PIDs 3490603, 3552561)
- Both syncoid jobs replicate beta/ai to tank/beta/ai recursively without privilege elevation
- Workdir: /Users/davec/.hermes/profiles/systems/workspace/pveroot

## Concepts
- syncoid ZFS replication
- Proxmox VE process monitoring

## Files
- `/usr/local/bin/syncoid-runner`
- `/usr/local/bin/syncoid`

_Importance: 4 · Confidence: 1_

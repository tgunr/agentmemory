---
type: CommandRun
title: ZFS sanoid snapshot health check on Proxmox VE
description: SSH to pve.root to inspect tank/alpha/data autosnaps and prune errors
resource: agentmemory://observation/obs_my1c1qx3_bac1ad6d0edc
tags: ["ZFS snapshots", "sanoid", "Proxmox VE", "snapshot retention and pruning", "commandrun"]
timestamp: 2026-12-24T09:01:52.647726+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

An SSH command was executed on pve.root to verify ZFS autosnapshot health for tank/alpha/data. It counted retention classes (54 daily, 9 monthly), identified the oldest and newest autosnaps, and checked sanoid.service journal for prune failures—none were reported. The command completed successfully, confirming the ZFS snapshot retention and pruning pipeline is operating normally.

## Facts
- Tool: terminal, task_id: 20260928_073419_a59040, duration: 18759ms, exit_code: 0
- SSH target: pve.root, dataset: tank/alpha/data, recursive snapshot listing filtered for autosnap
- Snapshot counts: 54 daily, 9 monthly
- Oldest snapshot: tank/alpha/data@autosnap_2025-05-01_00:06:12_monthly
- Newest snapshot: tank/alpha/data@autosnap_2026-12-24_00:00:39_daily
- No sanoid prune errors found in journalctl for sanoid.service in last 24 hours

## Concepts
- ZFS snapshots
- sanoid
- Proxmox VE
- snapshot retention and pruning

## Files
- `tank/alpha/data`

_Importance: 5 · Confidence: 1_

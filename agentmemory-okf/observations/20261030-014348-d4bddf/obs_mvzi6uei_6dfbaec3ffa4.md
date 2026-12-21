---
type: CommandRun
title: Remote ZFS/sanoid snapshot health check on pve
description: SSH to pve.root; verified sanoid services and recent autosnap ZFS snapshots across four datasets
resource: agentmemory://observation/obs_mvzi6uei_6dfbaec3ffa4
tags: ["ZFS snapshots", "sanoid automated snapshots", "systemd service status", "Proxmox VE storage monitoring", "ZFSスナップショット", "commandrun"]
timestamp: 2026-11-02T16:58:51.102975+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 4
confidence: 1
---
# Summary

An SSH command to pve.root checked the sanoid and sanoid-prune systemd services and listed the most recent autosnap ZFS snapshots for alpha/data, beta/ai, tank/alpha/data, and dpool/docker. sanoid was actively taking snapshots across multiple datasets, but beta/ai and tank/alpha/data have not received recent snapshots, and dpool/docker shows none, indicating potential backup gaps on those datasets.

## Facts
- Host: pve; local time Mon Nov 2 10:58:30 AM CST 2026 (16:58:30 UTC)
- systemctl: sanoid.service = activating; sanoid-prune.service = inactive
- journalctl showed sanoid taking hourly/daily/monthly/yearly snapshots for alpha/media/itunes, alpha/media/pictures, beta/clone/cnc-syncoid_pve_..., and home/davec/hermes around 16:58:48-16:58:50
- alpha/data@autosnap_2026-11-02_16:58:36_hourly exists (just created)
- beta/ai latest autosnap is daily from 2025-12-23 (stale, ~10 months old)
- tank/alpha/data latest autosnap is hourly from 2026-10-28 (stale, ~5 days old)
- dpool/docker produced no snapshot output

## Concepts
- ZFS snapshots
- sanoid automated snapshots
- systemd service status
- Proxmox VE storage monitoring
- ZFSスナップショット

## Files
- `ssh pve.root`

_Importance: 4 · Confidence: 1_

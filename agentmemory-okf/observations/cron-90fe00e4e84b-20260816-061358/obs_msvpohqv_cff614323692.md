---
type: discovery
title: Inspect backup monitoring script
description: Listing and reading backup-check-monthly.py
resource: agentmemory://observation/obs_msvpohqv_cff614323692
tags: ["ZFS monitoring", "sanoid", "syncoid", "remote system monitoring", "Python subprocess", "discovery"]
timestamp: 2026-08-16T11:18:20.105212+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260816_061358
importance: 4
confidence: 1
---
# Summary

The user inspected the contents of a system maintenance script designed to monitor backup health. The script performs remote checks via SSH on a Proxmox/ZFS host to ensure backups are running correctly.

## Facts
- Script location: /Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py
- The script monitors ZFS snapshots (sanoid), replication (syncoid), ZFS pools (tank), and rsync.net offsite storage.
- It uses SSH to execute commands on 'pve.root'.
- Checks include checking sanoid.timer status, ZFS autosnap timestamps, syncoid log errors, and ZFS pool health.

## Concepts
- ZFS monitoring
- sanoid
- syncoid
- remote system monitoring
- Python subprocess

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 4 · Confidence: 1_

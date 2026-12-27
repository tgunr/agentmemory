---
type: CommandRun
title: Fix backup-check-monthly ON_PVE flag and run health check
description: Changed ON_PVE detection to True since job runs natively on pve; script ran successfully but reported backup issues
resource: agentmemory://observation/obs_mxu7bssy_7d6a1b20781b
tags: ["ZFS backup monitoring", "sanoid/syncoid", "backup health check", "commandrun"]
timestamp: 2026-12-19T09:15:20.338531+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 6
confidence: 1
---
# Summary

The ON_PVE flag was incorrectly detecting the host, so it was hardcoded to True since the backup check runs natively on pve. The script then executed and reported the current backup system health: sanoid timer is inactive, the tank ZFS pool is down/unhealthy with missing parent datasets, while offsite backup storage is healthy at 32%. Desktop notifications failed due to D-Bus timeout, with alerts falling back to syslog.

## Facts
- Changed ON_PVE from `HOST in ('pve', 'hermes')` to `True` in ~/.hermes/profiles/systems/scripts/backup-check-monthly.py
- Script passes py_compile syntax check
- Sanoid timer: INACTIVE
- Syncoid: 0 errors in 7 days, 0 running, log not active in last 30 min
- Tank pool: DOWN (status unknown/full)
- Offsite backup: OK at 32% capacity
- Problems reported: sanoid.timer inactive, tank pool NOT healthy, missing tank parents (tank/dpool, tank/alpha/media, tank/alpha/sites)
- notify-send unavailable (D-Bus timeout); alert written to syslog instead
- Exit code 0

## Concepts
- ZFS backup monitoring
- sanoid/syncoid
- backup health check

## Files
- `~/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 6 · Confidence: 1_

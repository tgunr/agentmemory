---
type: file_edit
title: Update rsync.net backup check logic
description: Refactoring zpool command and parsing in backup-check-monthly.py
resource: agentmemory://observation/obs_mtoiu6s0_d50d84315f13
tags: ["zpool list", "SSH BatchMode", "Python string parsing", "sanoid-syncoid-operations", "file_edit"]
timestamp: 2026-09-05T15:12:07.627718+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

The check_rsync_net function was updated to use a more robust SSH command and a more precise zpool parsing method. This aligns the script with the current offsite target configuration (syncoid.polymicro.net) and replaces deprecated parsing logic.

## Facts
- Updated SSH command to include ConnectTimeout=10 and use -H (scriptable/headerless) mode for zpool list.
- Changed zpool output columns to: name,alloc,free,frag,cap,health for the 'data1' pool.
- Updated parsing logic to handle the new zpool output format and correctly extract capacity percentage.
- Added documentation noting that legacy backup@rsync.net is no longer a destination.

## Concepts
- zpool list
- SSH BatchMode
- Python string parsing
- sanoid-syncoid-operations

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 5 · Confidence: 1_

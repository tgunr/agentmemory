---
type: file_write
title: Monthly pve backup monitoring script
description: Python script checks sanoid, syncoid, tank pool, and offsite target
resource: agentmemory://observation/obs_mxu7fevq_cb58be80f211
tags: ["ZFS backup monitoring", "sanoid", "syncoid", "systemd timer", "cross-platform notifications", "file_write"]
timestamp: 2026-12-19T09:18:08.918225+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

The script implements monthly backup monitoring for pve by querying sanoid, syncoid, the tank ZFS pool, and the offsite target. It includes activity thresholds, critical error reporting, pool health checks, and cross-platform notification delivery.

## Facts
- Script runs on pve and uses native ZFS/systemctl commands.
- Sanoid check verifies sanoid.timer is active and lists latest autosnapshots for alpha/data, alpha/root, alpha/save, alpha/vz, alpha/www, and alpha/photo.
- Syncoid check counts logs modified within 48 hours, CRITICAL errors within 7 days, top 3 logs by critical count, running syncoid-runner processes, and logs modified within 30 minutes.
- Tank check reports pool health, used capacity, and missing expected parents: tank/dpool, tank/alpha/media, tank/alpha/sites.
- Offsite check connects as root to syncoid.polymicro.net using /root/.ssh/id_rsa.pve.root and queries the data1 pool.
- Alert delivery is cross-platform: macOS uses osascript, Linux uses notify-send with logger fallback.

## Concepts
- ZFS backup monitoring
- sanoid
- syncoid
- systemd timer
- cross-platform notifications

_Importance: 5 · Confidence: 1_

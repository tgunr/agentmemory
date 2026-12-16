---
type: CommandRun
title: Check ZFS pool status and Sanoid/Syncoid services
description: Remote inspection of pve.root via SSH
resource: agentmemory://observation/obs_msvpndde_e4d0a664c5a3
tags: ["ZFS pool status", "Sanoid", "Syncoid", "systemd service failure", "commandrun"]
timestamp: 2026-08-16T11:17:27.788550+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260816_061358
importance: 6
confidence: 1
---
# Summary

The command inspected the ZFS storage health and the status of backup services on the remote host. It revealed that the Sanoid/Syncoid monitoring service has failed, which may indicate issues with automated backups or snapshot management.

## Facts
- Six ZFS pools exist: alpha, beta, dpool, home, rpool, tank, and tmpool, all in ONLINE state.
- The 'tank' pool is the largest at 20T with 10.1T free.
- sanoid-syncoid-monitor.service has failed.
- syncoid-runner.service is currently in the 'activating' state.
- sanoid.service and syncoid.service are loaded but inactive (dead).

## Concepts
- ZFS pool status
- Sanoid
- Syncoid
- systemd service failure

_Importance: 6 · Confidence: 1_

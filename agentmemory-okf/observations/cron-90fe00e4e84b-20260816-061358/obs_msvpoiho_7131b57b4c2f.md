---
type: CommandRun
title: Check sanoid-syncoid-monitor service status
description: Debugging failed systemd service on pve
resource: agentmemory://observation/obs_msvpoiho_7131b57b4c2f
tags: ["systemd service failure", "status 203/EXEC", "missing executable", "sanoid", "commandrun"]
timestamp: 2026-08-16T11:18:21.079446+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260816_061358
importance: 6
confidence: 1
---
# Summary

The sanoid-syncoid-monitor service is failing to start because the specified executable script at /usr/local/bin/sanoid-syncoid-monitor.sh does not exist on the system. This results in a 203/EXEC systemd error.

## Facts
- Service 'sanoid-syncoid-monitor.service' is in 'failed' state
- Exit code is 203/EXEC
- Error: Failed to locate executable /usr/local/bin/sanoid-syncoid-monitor.sh: No such file or directory
- Service is triggered by sanoid-syncoid-monitor.timer

## Concepts
- systemd service failure
- status 203/EXEC
- missing executable
- sanoid

## Files
- `/etc/systemd/system/sanoid-syncoid-monitor.service`
- `/usr/local/bin/sanoid-syncoid-monitor.sh`

_Importance: 6 · Confidence: 1_

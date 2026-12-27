---
type: CommandRun
title: Sanoid monitor service failed on pve.root
description: Remote systemd check found sanoid-syncoid-monitor.service failing with exit code 2; syncoid-runner.timer is active
resource: agentmemory://observation/obs_mvcyfgrw_01c885c09c01
tags: ["systemd service failure", "Sanoid Syncoid monitoring", "systemd timer", "journalctl troubleshooting", "commandrun"]
timestamp: 2026-10-17T22:14:45.160655+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 7
confidence: 1
---
# Summary

An SSH diagnostic to pve.root checked failed units and tested the Sanoid/Syncoid monitoring service. The monitor service fails immediately with exit code 2 from its startup script, while the syncoid-runner timer is active. This indicates the monitoring path is broken and needs script/log diagnosis.

## Facts
- systemctl --failed on pve.root listed sanoid-syncoid-monitor.service as failed, described as Sanoid and Syncoid Monitoring Service.
- Starting sanoid-syncoid-monitor.service failed because ExecStart=/usr/local/bin/sanoid-syncoid-monitor.sh exited with status=2 and result=exit-code; CPU usage was 782ms.
- The unit is static and loaded from /etc/systemd/system/sanoid-syncoid-monitor.service, and is triggered by sanoid-syncoid-monitor.timer.
- syncoid-runner.timer was started successfully and reported active; the overall terminal command exit code was 0 despite the monitor service failure.

## Concepts
- systemd service failure
- Sanoid Syncoid monitoring
- systemd timer
- journalctl troubleshooting

## Files
- `/etc/systemd/system/sanoid-syncoid-monitor.service`
- `/usr/local/bin/sanoid-syncoid-monitor.sh`

_Importance: 7 · Confidence: 1_

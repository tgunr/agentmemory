---
type: FileRead
title: Read sanoid-syncoid-monitor systemd unit on pve.root
description: Remote systemd unit file inspected via SSH for the monitoring service
resource: agentmemory://observation/obs_mvcyeg7p_d69bd0681ed2
tags: ["systemd service unit", "oneshot service", "sanoid syncoid", "remote SSH file inspection", "fileread"]
timestamp: 2026-10-17T22:13:57.778750+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 2
confidence: 1
---
# Summary

The agent SSHed into pve.root and printed the contents of the systemd unit file for the Sanoid/Syncoid monitoring service. This reveals how the monitoring job is scheduled and launched on that host. It is useful context for understanding the backup monitoring setup.

## Facts
- Unit file located at /etc/systemd/system/sanoid-syncoid-monitor.service on host pve.root
- Unit description: "Sanoid and Syncoid Monitoring Service", Documentation points to https://github.com/jimsalterjrs/sanoid
- Service type is oneshot and starts after network.target
- ExecStart runs /usr/local/bin/sanoid-syncoid-monitor.sh
- Service has Nice=19 and Environment=TZ=UTC

## Concepts
- systemd service unit
- oneshot service
- sanoid syncoid
- remote SSH file inspection

## Files
- `/etc/systemd/system/sanoid-syncoid-monitor.service`

_Importance: 2 · Confidence: 1_

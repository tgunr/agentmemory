---
type: CommandRun
title: Remote systemd timer and failed unit check on pve.root
description: SSH check of sanoid/syncoid timers and failed services
resource: agentmemory://observation/obs_mvcydu1h_707ca298ab5c
tags: ["systemd timers", "sanoid", "syncoid", "failed units", "SSH remote diagnostics", "commandrun"]
timestamp: 2026-10-17T22:13:29.038646+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

Ran a remote systemd status check on pve.root via SSH. The sanoid-syncoid-monitor timer is enabled and active, but its service failed; syncoid-runner.timer is enabled but inactive and its service also failed. This suggests backup/sync monitoring may not be fully operational even though the timers are enabled.

## Facts
- syncoid-runner.timer is enabled but inactive on pve.root.
- sanoid-syncoid-monitor.timer is enabled and active on pve.root.
- sanoid-syncoid-monitor.service is in failed state.
- syncoid-runner.service is in failed state.
- The remote command exited with code 0 despite the failed units.

## Concepts
- systemd timers
- sanoid
- syncoid
- failed units
- SSH remote diagnostics

_Importance: 5 · Confidence: 1_

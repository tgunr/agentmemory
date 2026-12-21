---
type: CommandRun
title: Verified syncoid cron cleanup and revived syncoid.timer
description: Remote check on pve.root after cron cleanup and timer restart
resource: agentmemory://observation/obs_mvdprpic_74f6d3ac9415
tags: ["syncoid", "sanoid", "cron.d", "systemd timers", "syncoid-runner", "commandrun"]
timestamp: 2026-10-18T11:00:05.985016+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

The remote check confirmed the cleaned syncoid cron file still has 23 syncoid-runner entries and no windows/beta/data stale entries. Starting syncoid.timer succeeded, and the timer list showed the expected sanoid monitor, runner, and syncoid timer activity, while syncoid-cleanup.timer had no active schedule.

## Facts
- On pve.root, /etc/cron.d/syncoid-jobs contains 23 entries matching syncoid-runner.
- Grep found no entries matching windows|beta/data, so no stale cron entries remain.
- syncoid.timer was started and systemctl is-active reported active.
- systemd list-timers showed sanoid-syncoid-monitor.timer next due Mon 2026-10-19 00:00:00 CDT with 17h left, last run Sun 2026-10-18 00:00:00 CDT 6h ago.
- syncoid-cleanup.timer showed all dashes, indicating no active schedule.
- syncoid-runner.timer last ran Sun 2026-10-18 03:08:40 CDT, 2h 51min ago.
- syncoid.timer last ran Sun 2026-10-18 06:00:05 CDT, reported as 48ms ago, with syncoid.service.

## Concepts
- syncoid
- sanoid
- cron.d
- systemd timers
- syncoid-runner

## Files
- `/etc/cron.d/syncoid-jobs`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Check syncoid systemd timers on Proxmox host
description: SSH to pve.root, list-timers filtered for syncoid
resource: agentmemory://observation/obs_mve0fr84_610d48385fae
tags: ["systemd timers", "syncoid", "sanoid", "Proxmox ZFS replication", "commandrun"]
timestamp: 2026-10-18T15:58:44.110792+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

Ran systemctl list-timers on the Proxmox host pve.root via SSH to inspect syncoid-related systemd timers. Four timers were found, covering monitoring, replication scheduling, cleanup, and runner execution, all tied to ZFS backup/replication operations managed by sanoid/syncoid.

## Facts
- sanoid-syncoid-monitor.timer: next run Mon 2026-10-19 00:00:00 CDT, last ran Sun 2026-10-18 00:00:00 CDT
- syncoid.timer: next run Mon 2026-10-19 00:00:00 CDT, last ran Sun 2026-10-18 06:00:05 CDT
- syncoid-cleanup.timer: no scheduled or last run shown (likely disabled/inactive)
- syncoid-runner.timer: last ran Sun 2026-10-18 09:43:03 CDT, no next run shown
- Command executed via SSH with exit code 0 and no errors

## Concepts
- systemd timers
- syncoid
- sanoid
- Proxmox ZFS replication

## Files
- `/Users/davec/.hermes/profiles/systems/workspace/pveroot`

_Importance: 4 · Confidence: 1_

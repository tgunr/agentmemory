---
type: CommandRun
title: Checked syncoid stale blocks and runner status
description: SSH diagnostic to pve.root for syncoid config and systemd state
resource: agentmemory://observation/obs_mvdph1s5_402389cb619f
tags: ["syncoid configuration audit", "systemd timer and service state", "Proxmox remote host diagnostics", "commandrun"]
timestamp: 2026-10-18T10:51:48.673562+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

A terminal diagnostic on the pve.root host inspected syncoid configuration for stale replication targets and checked the runner service/timer. It found two stale-looking target blocks for alpha/windows and beta/data, no dpool container entries, and a timer that is active while its service is still activating. This matters for cleanup and sync health assessment.

## Facts
- SSH command to pve.root completed with exit code 0.
- /etc/syncoid/syncoid.conf lines 109-110 contain [alpha/windows] with destination_1 = tank/alpha/windows.
- /etc/syncoid/syncoid.conf lines 145-146 contain [beta/data] with destination_1 = tank/beta/data.
- No dpool/podman or dpool/docker entries were found in /etc/syncoid/syncoid.conf.
- syncoid-runner.timer is active and syncoid-runner.service is activating according to systemctl is-active output.

## Concepts
- syncoid configuration audit
- systemd timer and service state
- Proxmox remote host diagnostics

## Files
- `/etc/syncoid/syncoid.conf`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Enabled and started sanoid.timer systemd timer on pve
description: SSH to pve.root, verified timer activation and service configuration
resource: agentmemory://observation/obs_mvzi6apo_b8d8b2b17ab8
tags: ["systemd timer", "sanoid ZFS snapshot management", "systemd unit configuration", "commandrun"]
timestamp: 2026-11-02T16:58:25.589919+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 5
confidence: 1
---
# Summary

Ran an SSH command on pve.root to enable and start the sanoid.timer systemd timer, along with sanoid-prune.service. Verified the timer is enabled and active, confirmed the symlink in timers.target.wants, and inspected the sanoid.service unit file showing it runs sanoid --take-snapshots --verbose with a dependency on sanoid-prune.service.

## Facts
- Hostname: pve
- sanoid.timer symlink created: /etc/systemd/system/timers.target.wants/sanoid.timer → /usr/lib/systemd/system/sanoid.timer
- sanoid.timer status: enabled, active
- Timer last triggered: Mon 2026-11-02 10:58:22 CST (2s ago)
- ExecStart=/usr/sbin/sanoid --take-snapshots --verbose
- Wants=sanoid-prune.service, After=local-fs.target

## Concepts
- systemd timer
- sanoid ZFS snapshot management
- systemd unit configuration

## Files
- `/etc/systemd/system/timers.target.wants/sanoid.timer`
- `/etc/systemd/system/sanoid.service.wants/sanoid.timer`
- `/usr/lib/systemd/system/sanoid.timer`

_Importance: 5 · Confidence: 1_

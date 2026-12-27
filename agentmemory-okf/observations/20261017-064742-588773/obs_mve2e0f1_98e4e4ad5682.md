---
type: discovery
title: systemctl stop hangs on degraded pve.root host; disable timers via symlink removal
description: Memory entry added documenting workaround for timer disabling
resource: agentmemory://observation/obs_mve2e0f1_98e4e4ad5682
tags: ["systemd timer management", "degraded host workaround", "PVE systemd", "discovery"]
timestamp: 2026-10-18T16:53:21.925296+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 6
confidence: 1
---
# Summary

A memory entry was added documenting that systemctl stop hangs on a degraded pve.root host while is-active still works. The workaround is to remove timer symlinks directly from /etc/systemd/system/timers.target.wants/ or mask units. syncoid.timer and syncoid-runner.timer were disabled this way.

## Facts
- systemctl stop hangs on degraded pve.root host even though systemctl is-active works
- Direct symlink removal from /etc/systemd/system/timers.target.wants/ disables timers
- Alternative approach: mask units
- syncoid.timer and syncoid-runner.timer symlinks were removed to disable those timers
- Memory usage now at 95% (2,111/2,200 chars), 6 entries

## Concepts
- systemd timer management
- degraded host workaround
- PVE systemd

## Files
- `/etc/systemd/system/timers.target.wants/`

_Importance: 6 · Confidence: 1_

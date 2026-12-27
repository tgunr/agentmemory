---
type: discovery
title: systemctl stop hangs on degraded pve.root host
description: Workaround: remove timer symlinks directly from timers.target.wants
resource: agentmemory://observation/obs_mve2du2c_38b56892d17f
tags: ["systemd", "pve.root", "timer disable workaround", "syncoid", "discovery"]
timestamp: 2026-10-18T16:53:13.711663+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 7
confidence: 1
---
# Summary

A memory tool call failed because the required 'action' parameter was missing. The intended content captured an operational discovery: on a degraded pve.root host, systemctl stop hangs while is-active works. Timers were disabled via direct symlink removal from /etc/systemd/system/timers.target.wants/ (syncoid.timer, syncoid-runner.timer), with masking units as an alternative.

## Facts
- systemctl is-active works but systemctl stop hangs on degraded pve.root host
- Timers disabled by removing syncoid.timer and syncoid-runner.timer symlinks from /etc/systemd/system/timers.target.wants/
- Alternative workaround: mask units

## Concepts
- systemd
- pve.root
- timer disable workaround
- syncoid

## Files
- `/etc/systemd/system/timers.target.wants/`

_Importance: 7 · Confidence: 1_

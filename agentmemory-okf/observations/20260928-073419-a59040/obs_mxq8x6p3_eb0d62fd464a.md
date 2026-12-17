---
type: decision
title: Decision to re-enable syncoid-runner.timer
description: Resolving idle ZFS replication backups on PVE
resource: agentmemory://observation/obs_mxq8x6p3_eb0d62fd464a
tags: ["ZFS replication", "systemd timer", "syncoid", "Proxmox VE", "decision"]
timestamp: 2026-12-16T14:48:53.031418+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 6
confidence: 1
---
# Summary

The system identified that ZFS replication backups had stopped because the syncoid-runner.timer unit was disabled. After presenting options to the user, the instruction was given to immediately re-enable the timer to restore backup functionality.

## Facts
- ZFS replication backups were idle because syncoid-runner.timer was disabled
- ZFS pools are healthy and destinations are reachable
- User chose to "Re-enable syncoid-runner.timer now"

## Concepts
- ZFS replication
- systemd timer
- syncoid
- Proxmox VE

_Importance: 6 · Confidence: 1_

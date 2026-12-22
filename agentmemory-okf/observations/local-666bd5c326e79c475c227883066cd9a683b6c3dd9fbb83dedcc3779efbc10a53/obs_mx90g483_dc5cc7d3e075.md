---
type: CommandRun
title: Check apple-music-add-all user unit logs over SSH
description: SSH to root@10.1.2.1 and query journalctl for the apple-music-add-all user unit
resource: agentmemory://observation/obs_mx90g483_dc5cc7d3e075
tags: ["journalctl", "systemd user unit", "SSH diagnostics", "commandrun"]
timestamp: 2026-12-04T13:19:34.755006+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 2
confidence: 1
---
# Summary

A diagnostic SSH command was run against remote host 10.1.2.1 to inspect recent logs of the apple-music-add-all systemd user unit. The journal contained no entries for that unit, suggesting the service may not have run, is not registered, or logging is not configured for it.

## Facts
- Command used: ssh -o ConnectTimeout=10 root@10.1.2.1 'journalctl --user-unit apple-music-add-all -n 80 --no-pager 2>/dev/null | tail -80'
- Output was "-- No entries --" with exit code 0
- Target host is 10.1.2.1 and the unit is a systemd user unit named apple-music-add-all
- No log entries were available for that unit in the last 80 lines

## Concepts
- journalctl
- systemd user unit
- SSH diagnostics

_Importance: 2 · Confidence: 1_

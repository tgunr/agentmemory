---
type: CommandRun
title: Test zpool command invocation quoting for backup-check-monthly.py
description: Verified correct shell invocation form for zpool list
resource: agentmemory://observation/obs_mxu7c0l7_9d4f6861ea89
tags: ["ZFS zpool", "subprocess shell quoting", "backup monthly check", "commandrun"]
timestamp: 2026-12-19T09:15:30.427290+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 4
confidence: 1
---
# Summary

Tested two zpool invocation styles to determine how backup-check-monthly.py should call zpool. The unquoted form returns valid pool stats; wrapping the whole command in quotes causes shell to treat it as a single executable name and fail. This informs correct subprocess invocation in the script.

## Facts
- zpool tank status: size 20T, alloc 13.6T, free 6.36T, frag 16%, cap 68%, health ONLINE
- Unquoted shell command form succeeds (RC 0)
- Single-quoted entire-command form fails with RC 127 (command not found)
- Script /home/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py was chmod +x'd

## Concepts
- ZFS zpool
- subprocess shell quoting
- backup monthly check

## Files
- `/home/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 4 · Confidence: 1_

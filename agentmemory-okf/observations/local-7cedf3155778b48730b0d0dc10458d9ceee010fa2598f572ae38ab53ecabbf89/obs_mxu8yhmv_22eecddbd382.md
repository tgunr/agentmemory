---
type: CommandRun
title: List Hermes cron directory lock files
description: terminal command listing /Users/davec/.hermes/cron/
resource: agentmemory://observation/obs_mxu8yhmv_22eecddbd382
tags: ["cron lock files", "Hermes scheduler", "file-based locking", "commandrun"]
timestamp: 2026-12-19T10:00:58.567712+00:00
source: agentmemory
session_id: local-7cedf3155778b48730b0d0dc10458d9ceee010fa2598f572ae38ab53ecabbf89
importance: 3
confidence: 1
---
# Summary

A terminal command listed the Hermes cron directory, revealing numerous empty .fire-*.lock files used as lock markers for scheduled tasks. The command completed successfully, showing the cron system maintains separate zero-byte lock files per task.

## Facts
- Command: ls -la /Users/davec/.hermes/cron/ 2>/dev/null | head -20
- Directory contains multiple 0-byte .fire-*.lock files dated from August to December
- Command completed with exit code 0 in 239ms
- Files owned by user davec, group staff

## Concepts
- cron lock files
- Hermes scheduler
- file-based locking

## Files
- `/Users/davec/.hermes/cron/`

_Importance: 3 · Confidence: 1_

---
type: CommandRun
title: Ran diskutil apfs list to inspect Time Machine and APFS containers
description: Diagnostic command to check purgeable vs real free disk space on macOS
resource: agentmemory://observation/obs_mwz7xhsw_fbe1e817a306
tags: ["diskutil", "APFS container", "macOS disk space", "purgeable space", "commandrun"]
timestamp: 2026-11-27T16:51:21.056517+00:00
source: agentmemory
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
importance: 3
confidence: 1
---
# Summary

Executed diskutil apfs list filtered for "Time Machine" to distinguish purgeable from real free space. Output revealed a 3.4 TB Time Machine volume and two nearly-full APFS containers (disk5 at 97.3% with iOS Simulator, disk13 at 96.9%), providing disk capacity context for cleanup decisions.

## Facts
- Command: diskutil apfs list 2>&1 | grep -A 30 "Time Machine"
- Tool: terminal, exit_code: 0, is_error: false
- Time Machine volume mounted at /Volumes/Time Machine, 3.4 TB capacity consumed
- APFS Container disk5: 18.6 GB ceiling, 18.1 GB used (97.3%), contains iOS 27.0 Simulator volume
- APFS Container disk13: 9.5 GB ceiling, 9.2 GB used (96.9%)

## Concepts
- diskutil
- APFS container
- macOS disk space
- purgeable space

## Files
- `/Volumes/Time Machine`

_Importance: 3 · Confidence: 1_

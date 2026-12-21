---
type: CommandRun
title: Find command for leveler directories timed out
description: Searched /Users/davec for directories matching *leveler* with max depth 5
resource: agentmemory://observation/obs_mtbnxk8n_1904b1aa04f5
tags: ["file system search", "find command", "command timeout", "commandrun"]
timestamp: 2026-08-27T15:13:42.836980+00:00
source: agentmemory
session_id: 20260827_101104_eb3618
importance: 2
confidence: 1
---
# Summary

A terminal find command searching for case-insensitive directory names matching "*leveler*" under /Users/davec exceeded the 30-second timeout and returned exit code 124, indicating the filesystem scan was too slow for the allotted time limit.

## Facts
- Command: find /Users/davec -maxdepth 5 -type d -iname "*leveler*" 2>/dev/null | head -20
- Command timed out after 30 seconds with exit code 124
- Hint suggested raising timeout (foreground max 600s) or using background=true with notify_on_complete=true

## Concepts
- file system search
- find command
- command timeout

## Files
- `/Users/davec`

_Importance: 2 · Confidence: 1_

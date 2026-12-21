---
type: CommandRun
title: Directory search for level/leveler folders timed out
description: Terminal command under /Users/davec completed with exit code 124 after 60s
resource: agentmemory://observation/obs_mtbnz5p1_2f438d13ad33
tags: ["filesystem search", "find command", "timeout", "macOS path", "commandrun"]
timestamp: 2026-08-27T15:14:57.298445+00:00
source: agentmemory
session_id: 20260827_101104_eb3618
importance: 2
confidence: 1
---
# Summary

A filesystem search was started to locate directories matching leveler or level under /Users/davec. The recursive find over maxdepth 4 was too slow and hit the 60-second timeout, so no results were produced. Re-running with a longer timeout, background execution, or a narrower search path would be needed.

## Facts
- Command ran: find /Users/davec -maxdepth 4 -type d \( -iname "*leveler*" -o -iname "*level*" \) 2>/dev/null | head -30
- The command timed out after 60 seconds and returned exit code 124.
- No directory matches were returned because the command was terminated before completion.

## Concepts
- filesystem search
- find command
- timeout
- macOS path

_Importance: 2 · Confidence: 1_

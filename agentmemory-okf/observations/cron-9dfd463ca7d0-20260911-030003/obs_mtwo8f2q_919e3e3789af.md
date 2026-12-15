---
type: CommandRun
title: Run mirror-okf.sh script
description: Executing mirror script for session and observation export
resource: agentmemory://observation/obs_mtwo8f2q_919e3e3789af
tags: ["data mirroring", "session export", "command timeout", "commandrun"]
timestamp: 2026-09-11T08:05:19.056651+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260911_030003
importance: 4
confidence: 1
---
# Summary

The script attempted to mirror agent memory sessions and observations but failed to complete within the allocated 300-second window. The output indicates a significant volume of data (over 25k observations) was processed before the timeout occurred.

## Facts
- Command: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Exported 2114 OK sessions
- Exported 25381 observations
- Process terminated due to 300s timeout (Exit code 124)

## Concepts
- data mirroring
- session export
- command timeout

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 4 · Confidence: 1_

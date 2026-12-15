---
type: CommandRun
title: Run mirror-okf.sh script
description: Executing memory mirroring script via bash
resource: agentmemory://observation/obs_mu2dw3uo_8c39d49105a5
tags: ["memory mirroring", "data export", "command timeout", "commandrun"]
timestamp: 2026-09-15T08:02:25.534043+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260915_030002
importance: 4
confidence: 1
---
# Summary

The mirror-okf.sh script was executed to sync or export memory data, processing over 26k observations. The operation failed to complete within the default 120s timeout period.

## Facts
- Command: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- EXPORT_OK sessions=2232
- observations=26432
- Command timed out after 120s (exit code 124)

## Concepts
- memory mirroring
- data export
- command timeout

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 4 · Confidence: 1_

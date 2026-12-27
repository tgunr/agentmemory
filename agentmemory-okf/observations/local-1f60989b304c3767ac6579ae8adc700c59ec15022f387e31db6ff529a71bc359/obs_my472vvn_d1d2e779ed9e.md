---
type: CommandRun
title: mirror-okf.sh cron job timed out after 300s
description: Agent memory store path moved to PVE causing export failure
resource: agentmemory://observation/obs_my472vvn_d1d2e779ed9e
tags: ["agent memory mirroring", "shell script timeout", "HTTP paging fallback", "scope file missing", "commandrun"]
timestamp: 2026-12-26T09:06:06.179789+00:00
source: agentmemory
session_id: local-1f60989b304c3767ac6579ae8adc700c59ec15022f387e31db6ff529a71bc359
importance: 5
confidence: 1
---
# Summary

The mirror-okf.sh script ran as a cron task and hit its 300-second timeout. The direct export could not proceed because the agent memory store had been moved to PVE, leaving the scope file mem%3Asessions.bin unreadable at a nonexistent path. The script attempted an HTTP paging fallback, but that also timed out, resulting in exit code 124.

## Facts
- Executed command: bash /beta/ai/agentmemory-hooks/mirror-okf.sh
- Timeout set: 300 seconds
- Actual duration: 308026 ms (~5 min 8 s)
- Exit code: 124 (command timeout)
- Direct export failed: missing scope file mem%3Asessions.bin at /nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin
- Fell back to HTTP paging, which also timed out
- Task ID: cron:9dfd463ca7d0:34583d9159d2493ca338c5cefe6d9154

## Concepts
- agent memory mirroring
- shell script timeout
- HTTP paging fallback
- scope file missing

## Files
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_

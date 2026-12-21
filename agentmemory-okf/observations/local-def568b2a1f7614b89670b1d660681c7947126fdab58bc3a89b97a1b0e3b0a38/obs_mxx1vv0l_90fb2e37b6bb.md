---
type: CommandRun
title: mirror-okf.sh timed out after missing scope file
description: Cron task failed with exit 124; direct export and HTTP paging fallback both exceeded 300s
resource: agentmemory://observation/obs_mxx1vv0l_90fb2e37b6bb
tags: ["shell script timeout", "agent memory mirror", "HTTP paging fallback", "cron job failure", "commandrun"]
timestamp: 2026-12-21T09:06:17.157360+00:00
source: agentmemory
session_id: local-def568b2a1f7614b89670b1d660681c7947126fdab58bc3a89b97a1b0e3b0a38
importance: 5
confidence: 1
---
# Summary

The terminal ran bash /beta/ai/agentmemory-hooks/mirror-okf.sh under a 300-second timeout as part of a cron task. Direct export failed because the scope file /nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin does not exist, and the HTTP paging fallback also exceeded the timeout, producing exit code 124 and an error status after roughly 302.5 seconds.

## Facts
- Command: bash /beta/ai/agentmemory-hooks/mirror-okf.sh with timeout=300
- Duration: 302513 ms (~302.5s), exit code 124, status error
- Direct export failed: unreadable scope file mem%3Asessions.bin at '/nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin'
- Fell back to HTTP paging, which also timed out after 300s
- Task ID: cron:9dfd463ca7d0:f7aa87c37d14493da97a31b2f1c71f6c

## Concepts
- shell script timeout
- agent memory mirror
- HTTP paging fallback
- cron job failure

## Files
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: mirror-okf.sh cron job timed out after 300s
description: Cron task c9dfd463ca7d0 running bash /beta/ai/agentmemory-hooks/mirror-okf.sh
resource: agentmemory://observation/obs_my2rn2yn_83fa9d4e3ae6
tags: ["cron job", "shell script timeout", "agentmemory store", "HTTP paging fallback", "exit code 124", "commandrun"]
timestamp: 2026-12-25T09:06:08.447448+00:00
source: agentmemory
session_id: local-916a51387585184cdb36515206879e759d13b81b3a7eb511f5edd0b5b993c047
importance: 5
confidence: 1
---
# Summary

The mirror-okf.sh cron job attempted a direct export but failed because the agentmemory store path referenced a nonexistent location (/nonexistent-agentmemory-store-moved-to-pve) and the sessions.bin scope file was missing. It fell back to HTTP paging, but the overall command exceeded its 300-second timeout and exited with code 124 after running for approximately 306 seconds.

## Facts
- Command: bash /beta/ai/agentmemory-hooks/mirror-okf.sh, timeout=300s, workdir=/home/davec
- Exit code 124 (command timed out), status error, duration_ms=306124
- Direct export failed: unreadable scope file mem%3Asessions.bin at /nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin
- Fell back to HTTP paging before hitting the timeout
- Task ID: cron:9dfd463ca7d0:b671870187e245fd99945f7a851229ef

## Concepts
- cron job
- shell script timeout
- agentmemory store
- HTTP paging fallback
- exit code 124

## Files
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: mirror-okf.sh timed out after missing agent memory store
description: Cron task failed with exit 124 due to relocated storage path
resource: agentmemory://observation/obs_my2s0f5n_f0ee72ea32c7
tags: ["shell script timeout", "agent memory store migration", "HTTP paging fallback", "cron job failure", "commandrun"]
timestamp: 2026-12-25T09:16:30.779280+00:00
source: agentmemory
session_id: local-916a51387585184cdb36515206879e759d13b81b3a7eb511f5edd0b5b993c047
importance: 5
confidence: 1
---
# Summary

The mirror-okf.sh script failed because the agent memory store was moved to PVE and the expected sessions.bin file no longer exists at the old path. It attempted HTTP paging fallback but exceeded the 600-second timeout, resulting in exit code 124. This indicates the backup/mirror process depends on a storage location that has changed.

## Facts
- Command: bash /beta/ai/agentmemory-hooks/mirror-okf.sh in /home/davec with 600s timeout
- Exit code 124 (timeout) after 600686 ms duration
- Root cause: unreadable scope file at /nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin
- Fell back to HTTP paging but still hit the 600s timeout
- Task ID: cron:9dfd463ca7d0:b671870187e245fd99945f7a851229ef

## Concepts
- shell script timeout
- agent memory store migration
- HTTP paging fallback
- cron job failure

## Files
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`
- `/nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin`

_Importance: 5 · Confidence: 1_

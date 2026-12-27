---
type: CommandRun
title: Mirror script timed out after 600s due to missing session file
description: Cron task cron:9dfd463ca7d0:34583d9159d2493ca338c5cefe6d9154 running /beta/ai/agentmemory-hooks/mirror-okf.sh
resource: agentmemory://observation/obs_my47gyn6_209a5fa42c86
tags: ["command timeout", "agent memory synchronization", "file not found fallback", "cron job failure", "commandrun"]
timestamp: 2026-12-26T09:17:02.946422+00:00
source: agentmemory
session_id: local-1f60989b304c3767ac6579ae8adc700c59ec15022f387e31db6ff529a71bc359
importance: 5
confidence: 1
---
# Summary

A scheduled cron task executed the mirror-okf.sh shell script, which attempted a direct export but failed because the agent memory store path was moved to PVE and the sessions.bin file was not found. The script fell back to HTTP paging but ultimately timed out after 600 seconds, returning exit code 124.

## Facts
- Command: bash /beta/ai/agentmemory-hooks/mirror-okf.sh
- Exit code: 124 (timeout after 600 seconds)
- Duration: 601384 ms
- Error: direct export failed - unreadable scope file mem%3Asessions.bin at /nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin
- Fallback attempted: HTTP paging before timeout
- Task ID: cron:9dfd463ca7d0:34583d9159d2493ca338c5cefe6d9154

## Concepts
- command timeout
- agent memory synchronization
- file not found fallback
- cron job failure

## Files
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_

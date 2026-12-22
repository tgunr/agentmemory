---
type: CommandRun
title: mirror-okf.sh cron job timed out after 300s
description: Cron task failed due to missing agent memory scope file and fallback timeout
resource: agentmemory://observation/obs_mxyhbji9_3308d04a5d18
tags: ["shell script timeout", "agent memory store migration", "cron job failure", "HTTP paging fallback", "commandrun"]
timestamp: 2026-12-22T09:06:09.153499+00:00
source: agentmemory
session_id: local-e60408f13282da2669a03d6190cef043dae2dcec42f22fe908dd731a95e39b36
importance: 5
confidence: 1
---
# Summary

The mirror-okf.sh cron script failed because the agent memory store path was moved to PVE and the sessions.bin scope file is missing at the old path. After the direct export failure, the script attempted HTTP paging fallback but exceeded the 300-second timeout, resulting in exit code 124 and no successful mirror operation.

## Facts
- Command: bash /beta/ai/agentmemory-hooks/mirror-okf.sh with 300s timeout
- Exit code: 124 (command timed out after 300s)
- Direct export failed: unreadable scope file mem%3Asessions.bin at /nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin
- Script fell back to HTTP paging but still timed out
- Total duration: 303383ms
- Task ID: cron:9dfd463ca7d0:36e105d1485547f7aa7b56b8a8efa926

## Concepts
- shell script timeout
- agent memory store migration
- cron job failure
- HTTP paging fallback

## Files
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_

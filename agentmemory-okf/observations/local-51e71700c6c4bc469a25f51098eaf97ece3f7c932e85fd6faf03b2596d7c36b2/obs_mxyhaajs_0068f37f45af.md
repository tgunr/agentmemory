---
type: CommandRun
title: mirror-okf.sh cron job timed out after 300s
description: Cron task failed exporting agent memory store, falling back to HTTP paging
resource: agentmemory://observation/obs_mxyhaajs_0068f37f45af
tags: ["cron job", "shell script timeout", "agent memory store", "HTTP paging fallback", "exit code 124", "commandrun"]
timestamp: 2026-12-22T09:05:10.888392+00:00
source: agentmemory
session_id: local-51e71700c6c4bc469a25f51098eaf97ece3f7c932e85fd6faf03b2596d7c36b2
importance: 5
confidence: 1
---
# Summary

The mirror-okf.sh cron job failed because the agent memory store path was moved to PVE and the sessions.bin scope file is missing at the expected location. It attempted an HTTP paging fallback but exceeded the 300-second timeout, exiting with code 124. This indicates a broken store path or missing session data blocking the mirror process.

## Facts
- Executed bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh with 300s timeout
- Direct export failed: unreadable scope file mem%3Asessions.bin at /nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin
- Fell back to HTTP paging but command timed out after 300s (exit code 124)
- Task ID: cron:9dfd463ca7d0:da44b46992454ebc883ba77ac84b5865
- Duration: 300654ms, is_error: true

## Concepts
- cron job
- shell script timeout
- agent memory store
- HTTP paging fallback
- exit code 124

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_

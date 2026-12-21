---
type: CommandRun
title: mirror-okf.sh timed out after 300s during export
description: Post-tool-call hook reported command failure
resource: agentmemory://observation/obs_mxx1ufun_85e6dccd23cb
tags: ["command timeout", "file not found fallback", "HTTP paging", "agent memory export", "commandrun"]
timestamp: 2026-12-21T09:05:10.847876+00:00
source: agentmemory
session_id: local-e2f2dd67ee979a42b96410cf0d71b0360a9f0ef5d0460aec24a1423a3981cbf1
importance: 5
confidence: 1
---
# Summary

A scheduled cron task running mirror-okf.sh exceeded its 300-second timeout while attempting to export agent memory. The direct export path failed because the scope file mem%3Asessions.bin was missing from the relocated store path /nonexistent-agentmemory-store-moved-to-pve/, and the HTTP paging fallback could not finish in time. The command returned exit code 124 with status error.

## Facts
- Command: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Timeout: 300 seconds, exit code 124
- Duration: 301017 ms
- Direct export failed: scope file mem%3Asessions.bin not found at /nonexistent-agentmemory-store-moved-to-pve/
- Fallback to HTTP paging attempted but did not complete before timeout
- Task ID: cron:9dfd463ca7d0:91c2da89e5c341fdb9a332a040d4fa3a
- Tool call ID: call-498b6f29-685e-4c9f-b634-f013c7d7cd61

## Concepts
- command timeout
- file not found fallback
- HTTP paging
- agent memory export

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin`

_Importance: 5 · Confidence: 1_

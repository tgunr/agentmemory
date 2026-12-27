---
type: Error
title: mirror-okf.sh script timed out after 300 seconds
description: Cron task failed while attempting direct export and HTTP paging fallback
resource: agentmemory://observation/obs_my471pef_3e5b87518f9f
tags: ["shell script timeout", "agent memory store", "HTTP paging fallback", "error"]
timestamp: 2026-12-26T09:05:11.127426+00:00
source: agentmemory
session_id: local-4821934231eb40a7eca0d7e8dc5082dec92ac339c2d7cdcd61f8d1fb6b2176c1
importance: 5
confidence: 1
---
# Summary

The mirror-okf.sh script could not locate its memory store at the expected path and fell back to HTTP paging, but the operation exceeded the 300-second timeout and exited with code 124. The missing directory /nonexistent-agentmemory-store-moved-to-pve indicates the agent memory store has been relocated or is unavailable.

## Facts
- Command: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Timeout: 300s, exit code 124 (timeout)
- Direct export failed: unreadable scope file mem%3Asessions.bin at /nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin
- Fell back to HTTP paging but still hit the timeout
- Task ID: cron:9dfd463ca7d0:27edbbdfe834427c8d7c782bfa9dbffb

## Concepts
- shell script timeout
- agent memory store
- HTTP paging fallback

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_

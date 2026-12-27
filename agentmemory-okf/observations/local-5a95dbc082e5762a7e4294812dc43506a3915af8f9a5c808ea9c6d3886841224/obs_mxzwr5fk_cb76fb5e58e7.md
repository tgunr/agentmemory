---
type: CommandRun
title: mirror-okf.sh cron task timed out after 300s
description: Cron task c9dfd463ca7d0 failed with exit code 124
resource: agentmemory://observation/obs_mxzwr5fk_cb76fb5e58e7
tags: ["cron job", "shell script timeout", "HTTP paging fallback", "agent memory store", "commandrun"]
timestamp: 2026-12-23T09:05:57.824997+00:00
source: agentmemory
session_id: local-5a95dbc082e5762a7e4294812dc43506a3915af8f9a5c808ea9c6d3886841224
importance: 5
confidence: 1
---
# Summary

A scheduled cron task executed mirror-okf.sh but could not read the agent memory scope file at the expected path, triggering an HTTP paging fallback that ultimately exceeded the 300-second timeout and exited with code 124.

## Facts
- Command: bash /beta/ai/agentmemory-hooks/mirror-okf.sh with timeout=300s in workdir /home/davec
- Direct export failed: unreadable scope file /nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin (Errno 2)
- Fell back to HTTP paging, then command timed out after 300s (exit code 124)
- Task ID: cron:9dfd463ca7d0:3f9f7acc3ec64bed9aa7e7e6b73eeaa1; duration 305092ms

## Concepts
- cron job
- shell script timeout
- HTTP paging fallback
- agent memory store

## Files
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_

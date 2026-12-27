---
type: CommandRun
title: mirror-okf.sh cron job timed out after 300s
description: Terminal command failed with exit 124 during memory export
resource: agentmemory://observation/obs_my2rlugs_dbaf8f55a01e
tags: ["shell script timeout", "cron job", "memory export fallback", "HTTP paging", "commandrun"]
timestamp: 2026-12-25T09:05:10.780707+00:00
source: agentmemory
session_id: local-420384b3d92131a6f14b390ec8f6f7a7288e4f73f3e50735fcc50ea3ead91a39
importance: 5
confidence: 1
---
# Summary

The cron-triggered mirror-okf.sh script exceeded its 300-second timeout and exited with code 124. It first failed to read a scope file at /nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin and fell back to HTTP paging, but the operation never completed. This points to a missing or relocated memory store path blocking the export.

## Facts
- Command: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh with timeout=300 and workdir=/Users/davec
- Status: error, exit code 124, duration 301075 ms
- Direct export failed: unreadable scope file mem%3Asessions.bin at /nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin
- Fell back to HTTP paging but command timed out after 300s
- Triggered by cron task_id: cron:9dfd463ca7d0:3e77c188115248fe991b5400580fdbf6

## Concepts
- shell script timeout
- cron job
- memory export fallback
- HTTP paging

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_

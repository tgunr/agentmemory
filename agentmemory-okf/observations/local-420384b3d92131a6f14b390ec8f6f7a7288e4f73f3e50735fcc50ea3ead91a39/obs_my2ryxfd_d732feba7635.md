---
type: CommandRun
title: Cron shell script timed out after 600s
description: mirror-okf.sh failed direct export and hung on HTTP paging fallback
resource: agentmemory://observation/obs_my2ryxfd_d732feba7635
tags: ["shell script timeout", "cron job", "agent memory store migration", "HTTP paging fallback", "exit code 124", "commandrun"]
timestamp: 2026-12-25T09:15:21.145120+00:00
source: agentmemory
session_id: local-420384b3d92131a6f14b390ec8f6f7a7288e4f73f3e50735fcc50ea3ead91a39
importance: 6
confidence: 1
---
# Summary

A cron-triggered shell script (mirror-okf.sh) exceeded its 600-second timeout while running from /Users/davec. The direct export path referenced a nonexistent agent memory store at /nonexistent-agentmemory-store-moved-to-pve/, causing a fallback to HTTP paging that never completed. This indicates the memory store location has changed and the script configuration needs updating.

## Facts
- Command: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Workdir: /Users/davec
- Timeout: 600s, actual duration 602149ms, exit code 124
- Direct export failed: unreadable scope file mem%3Asessions.bin at /nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin
- Fell back to HTTP paging, which also hung until timeout
- Task ID: cron:9dfd463ca7d0:3e77c188115248fe991b5400580fdbf6

## Concepts
- shell script timeout
- cron job
- agent memory store migration
- HTTP paging fallback
- exit code 124

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin`
- `/Users/davec`

_Importance: 6 · Confidence: 1_

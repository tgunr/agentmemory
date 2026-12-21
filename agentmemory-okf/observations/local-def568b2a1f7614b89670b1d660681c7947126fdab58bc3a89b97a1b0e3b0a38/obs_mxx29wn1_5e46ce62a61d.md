---
type: CommandRun
title: mirror-okf.sh timed out after memory store path moved
description: Cron task failed with exit 124 due to missing sessions.bin and HTTP paging fallback
resource: agentmemory://observation/obs_mxx29wn1_5e46ce62a61d
tags: ["agent memory mirror", "command timeout", "HTTP paging fallback", "commandrun"]
timestamp: 2026-12-21T09:17:12.445196+00:00
source: agentmemory
session_id: local-def568b2a1f7614b89670b1d660681c7947126fdab58bc3a89b97a1b0e3b0a38
importance: 5
confidence: 1
---
# Summary

The mirror-okf.sh script attempted to export agent memory sessions but the configured store path had been moved to PVE, making mem%3Asessions.bin unreadable. It fell back to HTTP paging, yet the operation still exceeded the 600-second limit and terminated with exit code 124, indicating a persistent timeout in the memory mirror pipeline.

## Facts
- Command bash /beta/ai/agentmemory-hooks/mirror-okf.sh exceeded 600s timeout (exit code 124)
- Direct export failed: /nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin not found
- Fell back to HTTP paging but still timed out after 601256 ms
- Affected task ID: cron:9dfd463ca7d0:f7aa87c37d14493da97a31b2f1c71f6c

## Concepts
- agent memory mirror
- command timeout
- HTTP paging fallback

## Files
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`
- `/nonexistent-agentmemory-store-moved-to-pve/mem%3Asessions.bin`

_Importance: 5 · Confidence: 1_

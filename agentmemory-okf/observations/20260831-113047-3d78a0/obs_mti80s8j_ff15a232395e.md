---
type: CommandRun
title: Exported Abacus.ai deployment conversations
description: Fetched 9 deployments via API and aggregated 448 conversations to JSON
resource: agentmemory://observation/obs_mti80s8j_ff15a232395e
tags: ["API data export", "Abacus.ai", "JSON aggregation", "deployment conversations", "commandrun"]
timestamp: 2026-09-01T05:22:42.541339+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 4
confidence: 1
---
# Summary

A bash command used curl to fetch deployment conversations from the Abacus.ai API for 9 deployment IDs, saving individual JSON files to /tmp/abacus-export/. A Python script then aggregated all conversations into /tmp/abacus-export/all_convs.json, adding a _deploymentId field to each record. The export succeeded with exit code 0, collecting 448 total conversations across three non-empty deployments, with dates ranging from December 2025 to August 2026.

## Facts
- 9 deployment IDs queried: 8c5cbe314, 93e37339e, 9b6a28428, 89cf3e61c, 13a2d0c0a4, bf3a90cb4, 53fed2940, 13c2aaeb8e, 1216f3bb32
- Total conversations exported: 448
- Deployments with conversations: 8c5cbe314 (398), 89cf3e61c (15), 9b6a28428 (35); remaining 6 had 0
- Individual files saved to /tmp/abacus-export/convs_*.json
- Aggregated output written to /tmp/abacus-export/all_convs.json
- Conversation dates span 2025-12-21 to 2026-08-31
- API key redacted as [REDACTED_SECRET]

## Concepts
- API data export
- Abacus.ai
- JSON aggregation
- deployment conversations

## Files
- `/tmp/abacus-export/all_convs.json`
- `/tmp/abacus-export/convs_*.json`

_Importance: 4 · Confidence: 1_

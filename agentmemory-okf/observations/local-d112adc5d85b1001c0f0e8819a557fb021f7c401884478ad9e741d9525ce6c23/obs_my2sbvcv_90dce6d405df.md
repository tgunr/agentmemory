---
type: CommandRun
title: Node.js process hit JavaScript heap out of memory in agentmemory logs
description: Inspected agentmemory.log for FATAL ERROR entries and surrounding context
resource: agentmemory://observation/obs_my2sbvcv_90dce6d405df
tags: ["JavaScript heap out of memory", "Node.js memory leak", "agentmemory compression retry", "ログ解析", "commandrun"]
timestamp: 2026-12-25T09:25:24.991703+00:00
source: agentmemory
session_id: local-d112adc5d85b1001c0f0e8819a557fb021f7c401884478ad9e741d9525ce6c23
importance: 7
confidence: 1
---
# Summary

A diagnostic terminal command searched the agentmemory log for out-of-memory crashes and showed multiple JavaScript heap limit FATAL ERRORs, the most recent at line 20882. The lines around the crash show successful memory saves followed by a compression retry warning and a GC trace revealing a ~4GB heap, confirming the agentmemory worker is exhausting Node.js memory during observation compression. This matters because the system being observed is itself crashing from OOM while trying to compress observations.

## Facts
- Log file: /home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/logs/agentmemory.log
- FATAL ERROR entries found at lines 15432, 17708, 18022, and 20882: "Reached heap limit Allocation failed - JavaScript heap out of memory"
- Last crash occurred at line 20882, immediately following multiple "[agentmemory] info Memory saved" stdout entries
- A "[agentmemory] warn Observation retained for compression retry" warning appeared near the crash, with error text truncated as "Error: compr"
- GC log shows Mark-Compact of ~4038.7 MB down to ~4027.2 MB heap, indicating ~4GB process memory before OOM
- Command also listed worker processes matching index.mjs/agentmemory but process output was truncated
- Task ID: cron:df2ba22a5941:8175fa38d44e4fd293a6e6778f647e64; command duration 909ms; status ok

## Concepts
- JavaScript heap out of memory
- Node.js memory leak
- agentmemory compression retry
- ログ解析

## Files
- `/home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/logs/agentmemory.log`

_Importance: 7 · Confidence: 1_

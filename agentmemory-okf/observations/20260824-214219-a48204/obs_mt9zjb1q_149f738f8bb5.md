---
type: Error
title: Memory replace failed: stale old_text blocked TurboQuant port update
description: post_tool_call hook, memory tool batch rejected as all-or-nothing
resource: agentmemory://observation/obs_mt9zjb1q_149f738f8bb5
tags: ["memory write failure", "stale state / batch all-or-nothing", "TurboQuant serving ports", "Hermes configuration", "error"]
timestamp: 2026-08-26T11:03:00.779752+00:00
source: agentmemory
session_id: 20260824_214219_a48204
importance: 4
confidence: 1
---
# Summary

A memory write to update TurboQuant serving port verification failed because the old_text was stale — the current memory entry already differs (8B on :8008 vs :8088 claimed). Since the memory batch is all-or-nothing, the accompanying behavioral note about executing commands directly was also dropped. No changes were applied to memory.

## Facts
- Memory replace operation failed because old_text did not match the current memory entry (no entry matched)
- Current LIVE PORTS entry lists 8B TQ4 on :8008, but old_text claimed :8088 — the entry had already been updated since the old_text was captured
- Batch is all-or-nothing, so neither the replace nor the add operation was applied
- Intended new text: TurboQuant serving verified 2026-08-26 — 14B TQ4 on :8080 via tq_switch.sh 14; 27B serve_vlm on :8083 via LaunchAgent com.turboquant.serve; both confirmed generating; provider api: ports must match live ports or /model shows unreachable
- Intended add: user expects agent to RUN commands via terminal/background directly, not hand back paste-able scripts

## Concepts
- memory write failure
- stale state / batch all-or-nothing
- TurboQuant serving ports
- Hermes configuration

## Files
- `memory`

_Importance: 4 · Confidence: 1_

---
type: FileRead
title: Read model_switch.py provider curation logic
description: Hermes CLI model picker lines 2765-2834
resource: agentmemory://observation/obs_mt9ydgpd_0c235412880c
tags: ["model picker curation", "parallel cache prefetch", "provider alias filtering", "fileread"]
timestamp: 2026-08-26T10:30:28.558639+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

Read a slice of hermes_cli/model_switch.py showing the model picker curation logic. The code handles LM Studio fallback, parallel cache prefetching for authenticated providers, and filtering of Hermes-mapped providers to avoid alias duplicates and phantom aggregator entries.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py
- File size: 172360 bytes, 3989 total lines
- Lines read: 2765-2834 (offset 2765, limit 70), truncated result
- LM Studio fallback: if no live models and current is LM Studio with current_model, live is set to [current_model]
- Parallel cache prefetch warms provider model caches when >3 authed providers and refresh=False; exceptions swallowed as best-effort fallback
- Skips alias providers routing through aggregators (e.g. bare openai → openrouter) to avoid phantom picker rows causing silent provider switches
- Skips duplicate canonical profile entries so each distinct profile (e.g. kimi-coding, kimi-coding-cn) gets its own picker row

## Concepts
- model picker curation
- parallel cache prefetch
- provider alias filtering

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py`

_Importance: 3 · Confidence: 1_

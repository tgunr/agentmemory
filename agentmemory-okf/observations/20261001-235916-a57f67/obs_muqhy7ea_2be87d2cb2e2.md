---
type: FileRead
title: Inspect _effective_threshold_percent in context_compressor.py
description: Threshold floor logic for small context windows
resource: agentmemory://observation/obs_muqhy7ea_2be87d2cb2e2
tags: ["context compression", "threshold floor", "small context window", "fileread"]
timestamp: 2026-10-02T05:02:30.124065+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

Read the threshold and input-window helpers in ContextCompressor. Small-context models trigger compression at a raised floor (75% for windows under 512K), and the usable input budget subtracts the output token reservation from the total context length.

## Facts
- File: agent/context_compressor.py in ~/.hermes/hermes-agent
- _effective_threshold_percent(context_length, threshold_percent) raises threshold to at least _SMALL_CTX_THRESHOLD_PERCENT for contexts under _SMALL_CTX_WINDOW_LIMIT (512K)
- _effective_input_window(context_length, max_tokens) subtracts output reservation (max_tokens) from window, falling back to full window if result is non-positive

## Concepts
- context compression
- threshold floor
- small context window

## Files
- `agent/context_compressor.py`

_Importance: 3 · Confidence: 1_

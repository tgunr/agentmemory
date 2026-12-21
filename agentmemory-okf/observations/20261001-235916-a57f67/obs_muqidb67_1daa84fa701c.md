---
type: CommandRun
title: Inspecting token threshold cap logic in context compressor
description: grep output from agent/context_compressor.py in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_muqidb67_1daa84fa701c
tags: ["context compression", "token threshold cap", "auxiliary context ceiling", "contexto de compresión", "commandrun"]
timestamp: 2026-10-02T05:14:14.861439+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

A terminal grep extracted the _apply_threshold_tokens_cap method and its neighbouring _effective_threshold_percent static method from the Hermes agent's context compressor. The code shows how threshold_tokens is durably clamped against both a configured cap and an auxiliary context ceiling, with a special small-context floor of 75% for windows under 512K.

## Facts
- Function _apply_threshold_tokens_cap defined at line 2631 of agent/context_compressor.py
- Clamps self.threshold_tokens to _effective_threshold_cap(context_length) and to _aux_context_ceiling when present
- Comment notes durability so every recomputation honours the cap rather than a one-time assignment, referencing #114707
- Static method _effective_threshold_percent at line 2642 enforces a raise-only floor of 75% for contexts under 512K (_SMALL_CTX_WINDOW_LIMIT)
- Command exit code was 0 with no error

## Concepts
- context compression
- token threshold cap
- auxiliary context ceiling
- contexto de compresión

## Files
- `~/.hermes/hermes-agent/agent/context_compressor.py`

_Importance: 5 · Confidence: 1_

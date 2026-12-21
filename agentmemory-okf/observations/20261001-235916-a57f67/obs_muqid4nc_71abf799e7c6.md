---
type: CommandRun
title: Grep MINIMUM_CONTEXT_LENGTH references in context_compressor.py
description: Searched ~/.hermes/hermes-agent/agent/context_compressor.py for MINIMUM_CONTEXT_LENGTH usage
resource: agentmemory://observation/obs_muqid4nc_71abf799e7c6
tags: ["context window compression", "token estimation", "minimum context length floor", "commandrun"]
timestamp: 2026-10-02T05:14:06.406355+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

Ran a recursive grep in ~/.hermes/hermes-agent/agent/context_compressor.py to locate references to MINIMUM_CONTEXT_LENGTH. Found three occurrences: an import line and two comments describing how the constant acts as a floor in context window calculations.

## Facts
- MINIMUM_CONTEXT_LENGTH is imported at agent/context_compressor.py:40 alongside CHARS_PER_TOKEN, get_model_context_length, estimate_messages_tokens_rough, estimate_tokens_rough
- Line 2605 references MINIMUM_CONTEXT_LENGTH in a comment about triggering near the top when the floor binds on a small window
- Line 2661 references MINIMUM_CONTEXT_LENGTH as the floor for base calculation: (context_length - max_tokens) * threshold_percent

## Concepts
- context window compression
- token estimation
- minimum context length floor

## Files
- `agent/context_compressor.py`

_Importance: 3 · Confidence: 1_

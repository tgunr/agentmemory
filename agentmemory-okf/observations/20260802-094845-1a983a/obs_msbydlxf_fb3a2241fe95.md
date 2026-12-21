---
type: Search
title: Grep context_compressor context_length in agent_init.py
description: Targeted grep of Hermes agent initialization to map context compressor wiring and context_length usage
resource: agentmemory://observation/obs_msbydlxf_fb3a2241fe95
tags: ["context compressor", "context_length", "auto-compression thresholds", "ContextCompressor", "agent initialization", "search"]
timestamp: 2026-08-02T15:26:25.342980+00:00
source: agentmemory
session_id: 20260802_094845_1a983a
importance: 3
confidence: 1
---
# Summary

A targeted grep through agent_init.py mapped where the context compressor is selected, configured with model thresholds, and where its context_length is read or forwarded to logging and compression calls. This clarifies the auto-compression flow and how context limits are surfaced at runtime.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/agent/agent_init.py with grep pattern matching context_compressor.*context_length and context_compressor assignments; exit code 0, 0.07s, 887 bytes stdout
- Line 2408: agent.context_compressor = _selected_engine (engine selection)
- Line 2434: sets agent.context_compressor.model_thresholds from compression_model_thresholds
- Line 2446: instantiates ContextCompressor with configuration
- Line 2494: reads _ctx via getattr(agent.context_compressor, "context_length", 0)
- Line 2598: passes context_length=getattr(agent.context_compressor, "context_length", 0) into a call
- Lines 2701/2703: log context limit in tokens plus threshold_tokens and _cap_note, with 2703 for the auto-compression disabled case
- Lines 2710/2723: pass context_length=getattr(agent.context_compressor, "context_length", None) (may be None)

## Concepts
- context compressor
- context_length
- auto-compression thresholds
- ContextCompressor
- agent initialization

## Files
- `/Users/davec/.hermes/hermes-agent/agent/agent_init.py`

_Importance: 3 · Confidence: 1_

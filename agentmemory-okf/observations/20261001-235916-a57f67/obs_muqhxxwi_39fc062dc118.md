---
type: Search
title: Threshold references in context_compressor.py
description: grep for "threshold" in agent/context_compressor.py
resource: agentmemory://observation/obs_muqhxxwi_39fc062dc118
tags: ["context compression threshold", "model-specific threshold resolution", "raise-only small-context floor", "search"]
timestamp: 2026-10-02T05:02:17.824456+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

Search surfaced all threshold-related symbols in context_compressor.py: per-model resolution, raise-only small-context floor, token budget derivation, and ineffectiveness-strike handling. These are the core tuning points for compression triggering behavior.

## Facts
- File: agent/context_compressor.py in ~/.hermes/hermes-agent
- resolve_model_threshold() at line 1862: per-model threshold using longest matching model_thresholds key, else default
- _model_threshold_key_rank() at line 1850: match rank for one model_thresholds key
- threshold_tokens property at line 2110
- _effective_threshold_percent() applied at line 2088 as raise-only small-context floor
- threshold_percent derived after context_length resolves
- threshold-percent logging at line 2071
- threshold_percent floor logic at line 1178: at 50% incompressible below window
- ineffectiveness strike threshold logic at line 1164

## Concepts
- context compression threshold
- model-specific threshold resolution
- raise-only small-context floor

## Files
- `agent/context_compressor.py`

_Importance: 4 · Confidence: 1_

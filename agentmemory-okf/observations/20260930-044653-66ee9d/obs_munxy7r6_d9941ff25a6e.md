---
type: Search
title: Grep for DEFAULT_CONTEXT and fallback in model_metadata.py
description: Locate context-length fallback logic and default constants
resource: agentmemory://observation/obs_munxy7r6_d9941ff25a6e
tags: ["context length fallback", "DEFAULT_CONTEXT_LENGTHS", "model metadata", "search"]
timestamp: 2026-09-30T10:07:05.920156+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 3
confidence: 1
---
# Summary

Searched model_metadata.py for default-context and fallback references. Found the DEFAULT_CONTEXT_LENGTHS dict (line 290), family-pattern fallbacks, probe-tier fallbacks, Codex OAuth special-casing, and several fallback code paths including a silent-256K bug class.

## Facts
- File: /Users/davec/.hermes/hermes-agent/agent/model_metadata.py
- Line 252: descending probe tiers for unknown models; tier[0] is the default fallback
- Line 255: _FALLBACK_WARNED set dedupes fallback warnings per (model, base_url)
- Line 258: _warn_context_length_fallback function
- Line 287: family-pattern fallbacks used only when provider-aware sources miss
- Line 290: DEFAULT_CONTEXT_LENGTHS dict defined
- Line 615: Codex OAuth entitlement-specific window; persisted fallback would suppress revalidation
- Line 1171: persist provider-confirmed window, distinguishing from legacy Bedrock fallbacks
- Lines 1525-1532: comments re 256K fallback, muse-spark (1M), grok-4-fast/grok-4.20 (2M)
- Line 1544: longest key match against DEFAULT_CONTEXT_LENGTHS
- Line 1786: fallback for backend rejecting out-of-sequence versions
- Line 1891/1919: "memory" in-process hit and _apply_verified_bump(..., "fallback")
- Lines 2034-2070: probe-down fallback after endpoint detection fails; warns on silent 256K

## Concepts
- context length fallback
- DEFAULT_CONTEXT_LENGTHS
- model metadata

## Files
- `/Users/davec/.hermes/hermes-agent/agent/model_metadata.py`

_Importance: 3 · Confidence: 1_

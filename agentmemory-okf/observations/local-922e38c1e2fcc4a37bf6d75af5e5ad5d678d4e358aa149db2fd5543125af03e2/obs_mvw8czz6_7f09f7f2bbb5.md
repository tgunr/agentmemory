---
type: Search
title: Grep for context_length/max_tokens in session_usage.py
description: Searched gateway/session_usage.py for context length configuration references
resource: agentmemory://observation/obs_mvw8czz6_7f09f7f2bbb5
tags: ["context length tracking", "session usage metrics", "token counting", "search"]
timestamp: 2026-10-31T10:00:23.583157+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 4
confidence: 1
---
# Summary

A terminal grep command searched gateway/session_usage.py for references to context_length, context_max, and max_tokens. The results show context_length is used throughout session usage tracking, sourced from the compressor object, and consumed to populate context_used and context_max metrics in usage reporting. This reveals how the system tracks and reports context window consumption.

## Facts
- File searched: gateway/session_usage.py
- Search patterns: context_length, context_max, max_tokens
- Matches found at lines 32, 33, 45, 47, 48, 139, 144
- Lines 32-33: default stats dict sets context_length=None and config_context_length=None
- Line 45: context_length derived from compressor.context_length attribute
- Lines 47-48: stats include context_length and config_context_length fields
- Line 139: used/maximum extracted from stats via context_length key
- Line 144: usage.update called with context_used and context_max fields
- No matches found for max_tokens

## Concepts
- context length tracking
- session usage metrics
- token counting

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/session_usage.py`

_Importance: 4 · Confidence: 1_

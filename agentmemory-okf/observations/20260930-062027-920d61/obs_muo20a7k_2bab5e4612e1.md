---
type: Search
title: Found MoA reference aggregation functions in moa_loop.py
description: Searched for _guidance_inputs and _join_reference_outputs definitions
resource: agentmemory://observation/obs_muo20a7k_2bab5e4612e1
tags: ["Mixture-of-Agents (MoA) loop", "reference output aggregation", "privacy redaction", "degraded notice handling", "search"]
timestamp: 2026-09-30T12:00:40.872369+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 4
confidence: 1
---
# Summary

A file search located the definitions of _join_reference_outputs and _guidance_inputs in moa_loop.py, along with surrounding reference-accounting and privacy-redaction helpers. These functions form the core of the Mixture-of-Agents loop: joining advisor outputs into aggregator input, handling failed references, and computing degraded notices.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/agent/moa_loop.py
- _join_reference_outputs defined at line 796; renders numbered reference blocks for aggregator with optional degraded notice
- _guidance_inputs defined at line 827; filters failed references, applies privacy_full redaction, returns (agg_refs, degraded_notice, all_failed)
- Related helpers visible: _is_failed_reference (line 791), _degraded_notice (line 817), _sum_reference_accounting (line 804), _hash_messages (line 787)
- Total search count across context: 62 matches

## Concepts
- Mixture-of-Agents (MoA) loop
- reference output aggregation
- privacy redaction
- degraded notice handling

## Files
- `/Users/davec/.hermes/hermes-agent/agent/moa_loop.py`

_Importance: 4 · Confidence: 1_

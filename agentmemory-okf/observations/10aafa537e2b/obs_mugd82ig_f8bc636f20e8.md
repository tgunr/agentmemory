---
type: FileRead
title: Read moa_loop.py preset caching and reference accounting code
description: /Users/davec/.hermes/hermes-agent/agent/moa_loop.py lines 130-200
resource: agentmemory://observation/obs_mugd82ig_f8bc636f20e8
tags: ["Mixture of Agents (MoA) preset caching", "runtime cache TTL", "_RefAccounting dataclass", "reference system prompt", "fileread"]
timestamp: 2026-09-25T02:52:30.517535+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Read lines 130-200 of moa_loop.py revealing the MoA preset caching layer, runtime cache with 5-minute TTL, _RefAccounting cost/usage tracking dataclass, reference worker concurrency cap, tool result preview budget, and the reference system prompt that constrains advisor models from claiming tool execution. This establishes how references are cached, priced, and framed within the Mixture of Agents orchestration.

## Facts
- Preset cache keyed by (cfg_stamp, preset_name) with _preset_cache_lock; config stamp derived from file_signature of config stat
- _preset_cache.clear() ensures one live config stamp at a time when cfg_stamp is not None
- _runtime_cache is a dict keyed by tuple[str, str, str] with TTL of 300.0 seconds (5 minutes) to pick up rotated keys / base_url edits
- _MAX_REFERENCE_WORKERS = 8 caps concurrent reference calls for large presets
- _RefAccounting dataclass (slots=True) tracks usage, cost_usd, cost_status, cost_source, messages, output, model, provider, temperature
- _REFERENCE_TOOL_RESULT_BUDGET = 4000 chars; tool calls kept full, results head+tail previewed; aggregator gets full transcript
- _REFERENCE_SYSTEM_PROMPT instructs reference advisors they cannot call tools, run commands, browse, or access files/URLs; must never claim to have executed actions

## Concepts
- Mixture of Agents (MoA) preset caching
- runtime cache TTL
- _RefAccounting dataclass
- reference system prompt

## Files
- `/Users/davec/.hermes/hermes-agent/agent/moa_loop.py`

_Importance: 5 · Confidence: 1_

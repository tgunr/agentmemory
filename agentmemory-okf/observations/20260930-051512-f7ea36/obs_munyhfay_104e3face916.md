---
type: FileRead
title: Read usage and health probe functions in tui_gateway/server.py
description: Lines 2075-2175 of ~/.hermes/hermes-agent/tui_gateway/server.py
resource: agentmemory://observation/obs_munyhfay_104e3face916
tags: ["usage metrics aggregation", "cache hit ratio", "rolling latency and throughput", "active subagent count", "credential probing", "config health validation", "fileread"]
timestamp: 2026-09-30T10:22:02.168166+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 3
confidence: 1
---
# Summary

Read a section of tui_gateway/server.py containing usage aggregation, credential probing, and config health functions. The _get_usage function aggregates token usage, cache hit ratio, rolling latency/tps, active subagent count, and optional dev credits, mirroring CLI status bar behavior. Related probe functions check API key configuration and YAML config validity.

## Facts
- File read: ~/.hermes/hermes-agent/tui_gateway/server.py, lines 2075-2175
- Function _get_usage(agent) builds a usage dict with model, input/output/reasoning/prompt/completion/total tokens, and calls
- Uses context_compressor via agent.context_breakdown.context_usage_fields and reports compression_count
- Computes cache_hit_pct = session_cache_read_tokens / session_prompt_tokens when both are > 0
- Computes avg_latency_s and avg_tps from _api_latency_history and _api_output_history deques with NaN/absurd guards
- Reports active_subagents via tools.async_delegation.active_count()
- Dev-only dev_credits_spent_micros gated on HERMES_DEV_CREDITS env var
- Function _probe_credentials(agent) warns when no API key is configured for a provider
- Function _probe_config_health(cfg) warns on null YAML keys and unknown display.personality

## Concepts
- usage metrics aggregation
- cache hit ratio
- rolling latency and throughput
- active subagent count
- credential probing
- config health validation

## Files
- `~/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 3 · Confidence: 1_

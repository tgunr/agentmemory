---
type: FileRead
title: Read usage reporting functions from tui_gateway/server.py
description: Lines 1912-2010 of ~/.hermes/hermes-agent/tui_gateway/server.py
resource: agentmemory://observation/obs_mu9i8svc_9e45d77e1eac
tags: ["usage metrics collection", "token counting and cache hit ratio", "rolling latency/TPS calculation", "subagent tracking", "credential and config health probing", "fileread"]
timestamp: 2026-09-20T07:38:39.524730+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

Read lines 1912-2010 of tui_gateway/server.py revealing the _get_usage function that aggregates token usage, cache hit ratio, latency/TPS, active subagent count, and optional dev credits from an agent object. Also captured _probe_credentials and _probe_config_health helper functions. This shows how the TUI gateway collects and sanitizes usage metrics for status-bar parity with the classic CLI.

## Facts
- Function _get_usage(agent) builds a usage dict with model, input/output/reasoning/prompt/completion/total tokens, and calls from agent attributes using fallback attribute names.
- It merges context_usage_fields from agent.context_breakdown when agent.context_compressor exists, and adds compression_count.
- Cache-hit percentage is computed as session_cache_read_tokens / session_prompt_tokens * 100, only when both are positive.
- Rolling avg_latency_s and avg_tps are derived from _api_latency_history and _api_output_history deques (maxlen=10), with NaN/negative/absurd guards.
- active_subagents count comes from tools.async_delegation.active_count(), wrapped in contextlib.suppress(Exception).
- Dev-only dev_credits_spent_micros is gated on HERMES_DEV_CREDITS env var via is_truthy_value.
- _probe_credentials(agent) returns a warning string when no api_key is configured, or '' for keyless providers.
- _probe_config_health(cfg) warns on bare YAML keys with None values and unknown display.personality.
- All status-bar reads use contextlib.suppress(Exception) so usage reporting never breaks.
- Pattern mirrors classic CLI bar cli.py _get_status_bar_snapshot (PR #98250).

## Concepts
- usage metrics collection
- token counting and cache hit ratio
- rolling latency/TPS calculation
- subagent tracking
- credential and config health probing

## Files
- `~/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_

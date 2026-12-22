---
type: CommandRun
title: Located _get_usage usage reporting function and its call sites
description: grep across tui_gateway/*.py in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mvw8ckbk_35540e1a514d
tags: ["usage metrics collection", "token usage tracking", "context compression integration", "CLI status bar parity", "Python", "commandrun"]
timestamp: 2026-10-31T10:00:03.291756+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 5
confidence: 1
---
# Summary

A terminal grep searched the hermes-agent tui_gateway package for _get_usage references. The function is defined in server.py:1290 and aggregates token usage, context compression stats, cache hit ratio, and rolling latency/tokens-per-second from agent state, with defensive exception suppression. It is called from session handling, compression, auto-continue, and prompt turn modules across the codebase.

## Facts
- _get_usage(agent) is defined in tui_gateway/server.py:1290
- It builds a usage dict with model, input/output/reasoning/prompt/completion/total tokens, and session_api_calls
- It merges context_compressor fields via agent.context_breakdown.context_usage_fields and adds compression_count
- It optionally computes cache_hit_pct from session_cache_read_tokens/session_prompt_tokens
- It reads rolling _api_latency_history and _api_output_history deques for average velocity (latency/tps)
- All optional reads use contextlib.suppress(Exception) so usage reporting never breaks
- Call sites: tui_gateway/methods_session.py:1512, prompt_turn.py:929, server.py:1394/1886/1892, session_auto_continue.py:580, session_compression.py:280/297/302
- Comment notes parity with classic CLI bar cli.py _get_status_bar_snapshot / PR #98250

## Concepts
- usage metrics collection
- token usage tracking
- context compression integration
- CLI status bar parity
- Python

## Files
- `tui_gateway/server.py`
- `tui_gateway/methods_session.py`
- `tui_gateway/prompt_turn.py`
- `tui_gateway/session_auto_continue.py`
- `tui_gateway/session_compression.py`

_Importance: 5 · Confidence: 1_

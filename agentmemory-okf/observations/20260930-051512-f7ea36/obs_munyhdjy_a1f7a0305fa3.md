---
type: CommandRun
title: Usage model and _get_usage function located
description: Searched Usage class definition, _get_usage call sites, and status_bar config references
resource: agentmemory://observation/obs_munyhdjy_a1f7a0305fa3
tags: ["Usage data model", "context_usage_fields", "token usage tracking", "status_bar configuration", "commandrun"]
timestamp: 2026-09-30T10:21:59.827110+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 5
confidence: 1
---
# Summary

A terminal grep explored the Usage data model in contracts/common.py, located its consumer _get_usage in server.py with three call sites, and found the status_bar configuration default. This establishes how token/context/cost usage is typed and populated for the TUI gateway.

## Facts
- Usage class defined at tui_gateway/contracts/common.py line 19 with fields: model, input, output, reasoning, prompt, completion, total, calls, compressions, context_used/max/percent/source/estimated, cache_hit_pct/read/write, avg_latency_s, avg_tps, active_subagents, dev_credits_spent_micros, cost_usd, cost_status
- _get_usage(agent) -> dict defined at tui_gateway/server.py line 2075; called at lines 2175, 3314, 3320
- status_bar config key present at hermes_cli/config_defaults.py line 959
- Usage class docstring references tui_gateway/server.py::_get_usage and agent/context_breakdown.py::context_usage_fields

## Concepts
- Usage data model
- context_usage_fields
- token usage tracking
- status_bar configuration

## Files
- `tui_gateway/contracts/common.py`
- `tui_gateway/server.py`
- `hermes_cli/config_defaults.py`

_Importance: 5 · Confidence: 1_

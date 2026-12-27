---
type: CommandRun
title: Located statusBarSegments function and Usage contract model
description: Ran grep and sed in ~/.hermes/hermes-agent to inspect TUI status bar code and telemetry contracts
resource: agentmemory://observation/obs_mu9idn60_e77b24881ed9
tags: ["TypeScript function definition", "Pydantic/OpenModel data contract", "TUI status bar", "usage telemetry", "barra de estado TUI", "commandrun"]
timestamp: 2026-09-20T07:42:25.412311+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

A terminal command searched the TUI source for statusBarSegments and printed the Usage contract from common.py. The results show the status bar segment function is defined and consumed in appChrome.tsx, while the Usage OpenModel captures detailed telemetry for token usage, context, cache, latency, credits, and cost tracking.

## Facts
- statusBarSegments(cols: number): StatusBarSegments is exported in ui-tui/src/components/appChrome.tsx at line 319
- statusBarSegments is called at ui-tui/src/components/appChrome.tsx line 516 via const segs = statusBarSegments(cols)
- class Usage(OpenModel) is defined in tui_gateway/contracts/common.py, docstring references tui_gateway/server.py::_get_usage and agent/context_breakdown.py::context_usage_fields
- Usage model fields include model, input/output/reasoning/prompt/completion/total tokens, calls, compressions, context_used/max/percent/source/estimated, cache_hit_pct/read/write, avg_latency_s, avg_tps, active_subagents, dev_credits_spent_micros, cost_usd, cost_status
- class ProjectRef(Result) begins immediately after the Usage class in common.py

## Concepts
- TypeScript function definition
- Pydantic/OpenModel data contract
- TUI status bar
- usage telemetry
- barra de estado TUI

## Files
- `ui-tui/src/components/appChrome.tsx`
- `tui_gateway/contracts/common.py`

_Importance: 4 · Confidence: 1_

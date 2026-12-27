---
type: CommandRun
title: Inspected Usage type contract across Python and TypeScript
description: grep on common.py Usage class and gatewayTypes.ts imports
resource: agentmemory://observation/obs_mu9ibufj_8653422fe813
tags: ["Usage model", "gateway events", "shared types contract", "backend-frontend API contract", "commandrun"]
timestamp: 2026-09-20T07:41:01.515044+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Inspected the Usage data model shared between the Python gateway backend and TypeScript TUI frontend. The Python Usage class carries token usage fields (model, input, output, reasoning), while the TypeScript side imports a corresponding Usage type from shared gateway-events, indicating a typed contract across surfaces for billing/usage display.

## Facts
- Python class Usage(OpenModel) defined at line 17 of tui_gateway/contracts/common.py with fields: model (str), input (int), output (int), reasoning (int)
- Usage class docstring references tui_gateway/server.py::_get_usage and agent/context_breakdown.py::context_usage_fields
- TypeScript file ui-tui/src/gatewayTypes.ts imports Usage type from @hermes/shared/gateway-events along with GatewayEvent, GatewayEventName, InflightTurn, TranscriptMessage
- gatewayTypes.ts also imports UsageModelData from @hermes/shared/billing and defines cross-surface skin contract GatewaySkin = HermesSkin

## Concepts
- Usage model
- gateway events
- shared types contract
- backend-frontend API contract

## Files
- `~/.hermes/hermes-agent/tui_gateway/contracts/common.py`
- `~/.hermes/hermes-agent/ui-tui/src/gatewayTypes.ts`

_Importance: 5 · Confidence: 1_

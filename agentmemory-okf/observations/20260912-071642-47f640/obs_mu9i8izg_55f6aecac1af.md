---
type: CommandRun
title: Read shared value-shape contracts in common.py
description: tui_gateway/contracts/common.py via terminal sed
resource: agentmemory://observation/obs_mu9i8izg_55f6aecac1af
tags: ["Pydantic data contracts", "OpenModel extensible base class", "tui_gateway contracts", "common.py", "commandrun"]
timestamp: 2026-09-20T07:38:26.713251+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Read lines 1-60 and 208-260 of tui_gateway/contracts/common.py to inspect shared Pydantic value shapes. The file defines OpenModel as an extensible Result base, plus concrete contracts Usage, ProjectRef, McpServerStatus, StatusResult, EmptyResult, and EmptyPayload used across the TUI gateway. This matters because these models are imported widely and define the schema for results/payloads in the system.

## Facts
- File read: ~/.hermes/hermes-agent/tui_gateway/contracts/common.py
- OpenModel extends Result with model_config extra="allow" for extensible typed rows
- Usage extends OpenModel with fields model, input, output, reasoning, prompt, completion, total, calls, cost_usd, and context/cache metrics
- ProjectRef extends Result with id, slug, name, primary_path
- McpServerStatus and StatusResult extend OpenModel; EmptyResult extends Result; EmptyPayload extends Payload
- __all__ exports OpenModel, Usage, ProjectRef, McpServerStatus, StatusResult, EmptyResult, EmptyPayload among others

## Concepts
- Pydantic data contracts
- OpenModel extensible base class
- tui_gateway contracts
- common.py

## Files
- `~/.hermes/hermes-agent/tui_gateway/contracts/common.py`

_Importance: 5 · Confidence: 1_

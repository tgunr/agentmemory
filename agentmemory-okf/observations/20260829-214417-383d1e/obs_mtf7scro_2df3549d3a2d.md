---
type: CommandRun
title: Discover quick command implementation and retrieval
description: Searching for gateway methods and web frontend integration points
resource: agentmemory://observation/obs_mtf7scro_2df3549d3a2d
tags: ["quick commands", "tui gateway", "command substitution", "frontend-backend integration", "commandrun"]
timestamp: 2026-08-30T02:52:50.720308+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

The command searched for the implementation details of "quick commands" within the gateway and identified how the web desktop client consumes them. This maps the backend logic in `methods_tools.py` to the frontend component in `ModelPickerDialog.tsx`.

## Facts
- Gateway method `_substitute_quick_command_args` is defined in `hermes-agent/tui_gateway/methods_tools.py` at line 14.
- Quick commands are loaded via `_load_cfg().get("quick_commands", {})` in the gateway.
- The web frontend fetches or interacts with these commands via `hermes-agent/web/src/components/ModelPickerDialog.tsx`.

## Concepts
- quick commands
- tui gateway
- command substitution
- frontend-backend integration

## Files
- `hermes-agent/tui_gateway/methods_tools.py`
- `hermes-agent/web/src/components/ModelPickerDialog.tsx`

_Importance: 5 · Confidence: 1_

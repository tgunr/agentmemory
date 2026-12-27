---
type: Search
title: Search for function definitions in methods_tools.py
description: Inventory of @method handlers in TUI gateway tools module
resource: agentmemory://observation/obs_mtf2l8kh_83aa53a74242
tags: ["TUI gateway methods", "method handler registry", "process registry", "search"]
timestamp: 2026-08-30T00:27:20.606737+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 2
confidence: 1
---
# Summary

Searched methods_tools.py for top-level function definitions to inventory the TUI gateway's tool/method handlers. The file contains 219 matching definitions; output was truncated after showing early entries (battery, process, reload families). Use offset or a more specific pattern to view the remainder.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Pattern: ^(def |async def )_?[a-z_]+ — matched 219 definitions
- Output was truncated; full list requires offset or narrower pattern
- Visible handlers include _substitute_quick_command_args, system.battery, process.stop, process.list, process.kill, reload.mcp, reload.env
- All handlers are @method-decorated functions signature (rid, params: dict) -> dict

## Concepts
- TUI gateway methods
- method handler registry
- process registry

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 2 · Confidence: 1_

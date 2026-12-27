---
type: CommandRun
title: Registry and method resolution patterns found in TUI gateway
description: grep search for _registry, _methods, and _resolve_name definitions
resource: agentmemory://observation/obs_mt4iieb4_229ef3c0660c
tags: ["HandlerRegistry", "method resolution", "_resolve_name", "commandrun"]
timestamp: 2026-08-22T15:07:33.997627+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

A terminal grep searched the TUI gateway codebase for registry and method binding patterns, revealing that methods_tools.py instantiates HandlerRegistry and binds its method/profile_scoped attributes, while server.py defines a _resolve_name function at line 13568. This helps map how method handlers are registered and resolved in the gateway.

## Facts
- ~/.hermes/hermes-agent/tui_gateway/methods_tools.py line 9: _registry = HandlerRegistry()
- methods_tools.py line 10: method = _registry.method
- methods_tools.py line 11: _profile_scoped = _registry.profile_scoped
- ~/.hermes/hermes-agent/tui_gateway/server.py line 13568: def _resolve_name(name: str) -> str
- process_registry imported and used in methods_tools.py at lines 61, 63, 91, 93, 98, 1690, 1692

## Concepts
- HandlerRegistry
- method resolution
- _resolve_name

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `~/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 5 · Confidence: 1_

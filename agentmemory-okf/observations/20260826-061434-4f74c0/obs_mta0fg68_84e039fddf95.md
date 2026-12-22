---
type: Search
title: Search for quick_commands and profile code in methods_tools.py
description: Pattern def _load_cfg|quick_commands|profile matched in tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mta0fg68_84e039fddf95
tags: ["quick commands", "profile-scoped configuration", "HERMES_HOME override", "slash.exec handler", "search"]
timestamp: 2026-08-26T11:28:00.413369+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 5
confidence: 1
---
# Summary

A file search revealed how quick_commands are loaded through _load_cfg() and how profile-scoped HERMES_HOME overrides are applied for slash.exec command handling. Key code paths include command discovery around line 328, command execution resolution around line 463, and profile home rebinding around lines 1218-1226. Results were truncated, indicating additional matches exist beyond the shown output.

## Facts
- Search file: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Pattern used: def _load_cfg|quick_commands|profile
- Line 7: from .method_ctx import HandlerRegistry
- Line 11: _profile_scoped = _registry.profile_scoped
- Line 14: def _substitute_quick_command_args(cmd: str, arg: str) -> str
- Line 328: qcmds = _load_cfg().get("quick_commands", {}) or {} for command discovery
- Line 463: qcmds = _load_cfg().get("quick_commands", {}) to resolve command name before exec
- Lines 1218-1226: HERMES_HOME rebound to session["profile_home"] for slash.exec handler (#88023)
- Total matches: 236, output truncated

## Concepts
- quick commands
- profile-scoped configuration
- HERMES_HOME override
- slash.exec handler

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_

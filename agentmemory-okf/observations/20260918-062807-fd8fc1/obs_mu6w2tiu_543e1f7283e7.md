---
type: CommandRun
title: Located _dispatch_quick in TUI gateway methods file
description: Grep and line count of ~/.hermes/hermes-agent/tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mu6w2tiu_543e1f7283e7
tags: ["grep", "Python", "TUI gateway", "dispatch pipeline", "methods_tools.py", "commandrun"]
timestamp: 2026-09-18T11:42:36.530495+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 2
confidence: 1
---
# Summary

A code execution tool searched the TUI gateway dispatch implementation to find quick-dispatch and substitute handling. The results place the quick dispatch helper at line 491 and include it in the dispatch pipeline at line 843.

## Facts
- grep for '_dispatch_quick' and '_substitute' returned no _substitute matches and found _dispatch_quick at line 491: def _dispatch_quick(rid, params, session, name, arg):
- Line 843 contains stages = (_dispatch_quick, _dispatch_plugin, _dispatch_bundle, _dispatch_skill, _SLASH_BUILTINS.get(name))
- File has 1490 lines; both grep/line-count commands exited 0.

## Concepts
- grep
- Python
- TUI gateway
- dispatch pipeline
- methods_tools.py

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 2 · Confidence: 1_

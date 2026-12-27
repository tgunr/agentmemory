---
type: Search
title: Located _dispatch_quick in methods_tools.py
description: Quick command dispatch stage in TUI gateway
resource: agentmemory://observation/obs_mto69uxm_c2a5e67ebf9b
tags: ["quick commands", "command dispatch", "JSON-RPC", "sanitized environment", "search"]
timestamp: 2026-09-05T09:20:23.766556+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

The search found the quick-command dispatch entry point in the TUI gateway methods module. It confirms that quick commands are configuration-driven and that exec-type commands receive special sanitized-environment handling.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Function _dispatch_quick is defined at line 465.
- It is one of the command.dispatch stages taking (rid, params, session, name, arg).
- It looks up name in _load_cfg().get("quick_commands", {}).
- If no quick command is found, it returns None to fall through.
- If qc.get("type") == "exec", it proceeds into exec handling with a sanitized environment.

## Concepts
- quick commands
- command dispatch
- JSON-RPC
- sanitized environment

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_

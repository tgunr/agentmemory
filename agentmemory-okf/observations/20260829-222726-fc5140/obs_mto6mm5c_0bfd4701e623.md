---
type: Search
title: command.dispatch routing in methods_tools.py
description: Search for _dispatch_quick and text/arg param handling
resource: agentmemory://observation/obs_mto6mm5c_0bfd4701e623
tags: ["command dispatch", "quick commands", "slash commands", "search"]
timestamp: 2026-09-05T09:30:18.910039+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

Inspection of the TUI gateway command dispatch path. The command.dispatch RPC resolves the slash command name and argument from params, then runs through a prioritized list of dispatchers (quick commands, plugins, bundles, skills, built-ins). Quick commands support exec type with a sanitized environment. 34 total matches across the file.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- _dispatch_quick signature: (rid, params, session, name, arg) at line 487
- _dispatch_quick loads quick_commands config, handles type "exec" with sanitized subprocess env
- command.dispatch method at line 840 resolves name/arg via _resolve_name(params.get("name"...), params.get("arg", ""))
- Dispatch stage order (load-bearing): quick > plugin > bundle > skill > built-in slash commands
- Stages filtered for None and iterated; first non-None result returned

## Concepts
- command dispatch
- quick commands
- slash commands

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_

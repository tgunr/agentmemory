---
type: FileRead
title: Read _dispatch_quick in methods_tools.py
description: Inspecting quick command dispatch logic around lines 487-496
resource: agentmemory://observation/obs_mto6mvff_f6640b8a0859
tags: ["quick commands dispatch", "subprocess environment sanitization", "fileread"]
timestamp: 2026-09-05T09:30:30.937105+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 3
confidence: 1
---
# Summary

Read a small slice of methods_tools.py revealing the start of _dispatch_quick, which handles quick command execution. It looks up a named quick command, returns None if absent, and for exec-type commands constructs a sanitized environment and expands argument placeholders. The read was truncated at line 496.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py (1410 lines, 70343 bytes)
- Function: _dispatch_quick(rid, params, session, name, arg)
- Loads quick_commands config via _load_cfg().get("quick_commands", {}).get(name)
- Returns None when no matching quick command found
- For type "exec", builds sanitized subprocess env via _tools_mod("tools.environments.local").build_subprocess_env()
- Expands $1 / $@ placeholders so the prompt reaches the script

## Concepts
- quick commands dispatch
- subprocess environment sanitization

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_

---
type: FileRead
title: Read methods_tools.py with active git merge conflict
description: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py lines 10-69 of 2152
resource: agentmemory://observation/obs_mto4lb6q_be0a8cf23ded
tags: ["Git merge conflict", "Shell argument substitution (shlex.quote, shlex.split)", "RPC handler decorator / middleware pattern", "fileread"]
timestamp: 2026-09-05T08:33:18.815186+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 4
confidence: 1
---
# Summary

Read the top of methods_tools.py and discovered an unresolved git merge conflict. The HEAD side introduces shell argument substitution for quick commands ($1/$@ with shlex quoting), while the incoming side introduces a _profile_scoped_rpc decorator for wrapping RPC handlers with profile scoping, required param checks, and live session resolution. Both definitions collide at module scope, indicating a merge needs resolution before the module can load cleanly.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- File is 2152 lines, 101523 bytes; read showed lines 10-69 (offset 10, limit 60, truncated)
- Active git merge conflict between HEAD and incoming branches visible between lines 17-69
- HEAD branch defines _substitute_quick_command_args(cmd, arg) replacing $1/$@ using shlex.quote/shlex.split with fallback for unbalanced quotes
- Incoming branch defines _profile_scoped_rpc(fail_code, *, required, catch_resolve, prefix, scoped, live_session) decorator factory wrapping RPC handlers
- Module imports HandlerRegistry and bind_module from .method_ctx; creates _registry, method, _profile_scoped at module level

## Concepts
- Git merge conflict
- Shell argument substitution (shlex.quote, shlex.split)
- RPC handler decorator / middleware pattern

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_

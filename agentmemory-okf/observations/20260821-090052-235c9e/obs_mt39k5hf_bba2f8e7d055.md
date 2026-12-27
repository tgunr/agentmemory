---
type: FileRead
title: Read methods_tools.py MCP reload and reload.env logic
description: Lines 230-259 of /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mt39k5hf_bba2f8e7d055
tags: ["MCP reload coordination", "session agent refresh vs full reload", "reload.env method handler", "environment variable reloading", "fileread"]
timestamp: 2026-08-21T18:09:13.152774+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

Read a section of methods_tools.py containing MCP session reload coordination logic and the reload.env method handler. The reload logic uses a lock to decide between a lightweight session agent refresh or a full reload based on generation and revision checks. The reload.env handler re-reads environment variables without restarting the TUI, matching classic CLI behavior.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- File is 2588 lines total, 101056 bytes; read was truncated at offset 230 with limit 30
- Lines 231-242 show MCP reload logic under _mcp_reload_lock checking leader_completed and rev_satisfied, branching to _refresh_session_agent() or _do_full_reload(), then calling _finish_reload(rid, params, coalesced=coalesced)
- Exception handler returns _err(rid, 5015, str(e)) with error code 5015
- Lines 247-259 define @method("reload.env") which re-reads ~/.hermes/.env via hermes_cli.config.reload_env, matching classic CLI's /reload handler
- reload.env docstring notes credential pool/provider routing for already-constructed agents does not auto-rebuild; users should follow with /new for brand-new credential resolution

## Concepts
- MCP reload coordination
- session agent refresh vs full reload
- reload.env method handler
- environment variable reloading

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_

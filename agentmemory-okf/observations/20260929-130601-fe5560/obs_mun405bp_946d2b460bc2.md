---
type: CommandRun
title: Located session workdir and db accessor functions in tui_gateway
description: grep searches for _lock_in_submit_turn, _session_cwd, and _session_db definitions
resource: agentmemory://observation/obs_mun405bp_946d2b460bc2
tags: ["Python function definition lookup", "session_workdir", "session database accessor", "commandrun"]
timestamp: 2026-09-29T20:08:47.602258+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Ran grep searches inside the hermes-agent tui_gateway package to locate key session-related function definitions. Found _lock_in_submit_turn in methods_prompt.py, _session_cwd at line 176 of session_workdir.py, and _session_db at line 552 of session_workdir.py. These locations support understanding how session cwd and database accessors are used in the TUI gateway.

## Facts
- _lock_in_submit_turn defined at /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py:529
- _session_cwd(session: dict | None) -> str defined at /Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py:176
- _session_db(session: dict) defined at /Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py:552

## Concepts
- Python function definition lookup
- session_workdir
- session database accessor

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py`

_Importance: 4 · Confidence: 1_

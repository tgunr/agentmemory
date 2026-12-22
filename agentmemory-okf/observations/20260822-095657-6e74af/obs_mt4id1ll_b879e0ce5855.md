---
type: CommandRun
title: ImportError when testing _methods for /route in develop profile
description: Diagnostic command to reproduce /route error under HERMES_HOME=develop
resource: agentmemory://observation/obs_mt4id1ll_b879e0ce5855
tags: ["Python ImportError", "module attribute missing", "command dispatch", "TUI gateway", "commandrun"]
timestamp: 2026-08-22T15:03:24.246153+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

A diagnostic command was run to find out what error the develop profile shows for /route by importing _methods from tui_gateway.methods_tools. The import failed because _methods is not defined in that module, indicating the route command dispatch path needs to be located elsewhere or the module structure differs from what the test assumed.

## Facts
- Command ran: venv/bin/python -c "from tui_gateway.methods_tools import _methods" with HERMES_HOME=~/.hermes/profiles/develop
- Result: ImportError: cannot import name '_methods' from 'tui_gateway.methods_tools' (/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py)
- Exit code was 0 because output was piped through tail -20
- The _methods symbol does not exist in tui_gateway/methods_tools.py, so command.dispatch lookup cannot proceed this way

## Concepts
- Python ImportError
- module attribute missing
- command dispatch
- TUI gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_

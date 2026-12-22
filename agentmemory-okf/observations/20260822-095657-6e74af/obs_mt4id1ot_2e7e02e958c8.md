---
type: CommandRun
title: Develop profile /classify probe hit _methods ImportError
description: Diagnostic dispatch call for /classify failed before executing due to a missing Python import.
resource: agentmemory://observation/obs_mt4id1ot_2e7e02e958c8
tags: ["Hermes agent", "TUI gateway", "Python import error", "command.dispatch", "develop profile", "tui_gateway.methods_tools", "commandrun"]
timestamp: 2026-08-22T15:03:24.362283+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

A probe was run to see what error the develop profile shows for /classify by invoking command.dispatch through tui_gateway.methods_tools. It failed during import because _methods is not available in that module, so the classification path was not actually exercised. The next step is to inspect the module's exports and dispatch interface.

## Facts
- Command ran in ~/.hermes/hermes-agent with HERMES_HOME=~/.hermes/profiles/develop using venv/bin/python.
- Probe called tui_gateway.methods_tools._methods['command.dispatch'] with name 'classify', arg 'debug a traceback', and empty session_id.
- Python raised ImportError: cannot import name '_methods' from tui_gateway.methods_tools (/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py).
- The shell command reported exit_code 0, likely because stderr was piped through tail.

## Concepts
- Hermes agent
- TUI gateway
- Python import error
- command.dispatch
- develop profile
- tui_gateway.methods_tools

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_

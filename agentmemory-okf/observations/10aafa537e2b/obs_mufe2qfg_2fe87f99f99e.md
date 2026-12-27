---
type: CommandRun
title: bang_shell smoke test fails on Python union type syntax
description: Import chain breaks at hermes_cli/cli_output.py due to int | None annotation
resource: agentmemory://observation/obs_mufe2qfg_2fe87f99f99e
tags: ["Python type hints", "PEP 604 union types (X | None)", "Python 3.10 compatibility", "bang command gateway", "commandrun"]
timestamp: 2026-09-24T10:28:35.014326+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

A smoke test intended to validate gateway/bang_shell functions failed before any assertions ran. Importing gateway.bang_shell triggers a chain through hermes_cli modules that breaks at cli_output.py, where the type hint `int | None` is unsupported by the installed Python version (pre-3.10). This is a version compatibility issue blocking module import.

## Facts
- Python smoke test for gateway.bang_shell (is_bang_command, parse_bang_command, check_bang_approval, run_bang_command) run from ~/.hermes/hermes-agent
- Import failed with TypeError: unsupported operand type(s) for |: 'type' and 'NoneType'
- Error occurs at /Users/davec/.hermes/hermes-agent/hermes_cli/cli_output.py line 29: def print_truncated(more: int | None, hint: str = "") -> None:
- Cause: X | None union type syntax requires Python 3.10+; runtime Python is older
- Import chain: gateway/__init__.py → gateway/config.py → hermes_cli/config.py → hermes_cli/cli_output.py
- No bang_shell assertions executed; script aborted at import
- Terminal exit_code reported 0; approval note: auto-approved by smart approval

## Concepts
- Python type hints
- PEP 604 union types (X | None)
- Python 3.10 compatibility
- bang command gateway

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/bang_shell.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_output.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`
- `/Users/davec/.hermes/hermes-agent/gateway/config.py`
- `/Users/davec/.hermes/hermes-agent/gateway/__init__.py`

_Importance: 5 · Confidence: 1_

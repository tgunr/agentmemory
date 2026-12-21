---
type: Error
title: Terminal call failed due to code vs command parameter
description: Intended inspection of Bang gateway wiring did not execute
resource: agentmemory://observation/obs_mufmqryn_8833d366f1fd
tags: ["terminal tool parameter error", "shell command execution", "grep", "Hermes agent gateway", "Bang shell", "error"]
timestamp: 2026-09-24T14:31:13.675093+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 2
confidence: 1
---
# Summary

A terminal tool call failed before execution because the payload used code instead of command. The intended checks covered gateway wiring for Bang in hermes-agent, including gateway/run_inbound.py, hermes_cli/bang_shell.py, and tui_gateway files. The next step should retry with the correct terminal(command=...) parameter.

## Facts
- The terminal tool received a 'code' parameter instead of a shell command in 'command'.
- The error instructed to use terminal(command=...) for shell commands or execute_code(code=...) for Python.
- The intended command grepped gateway/run_inbound.py for 'bang', inspected hermes_cli/bang_shell.py, and listed tui_gateway Python files under ~/.hermes/hermes-agent.
- No command output or file contents were returned because the call failed before execution.

## Concepts
- terminal tool parameter error
- shell command execution
- grep
- Hermes agent gateway
- Bang shell

## Files
- `~/.hermes/hermes-agent/gateway/run_inbound.py`
- `~/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 2 · Confidence: 1_

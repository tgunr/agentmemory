---
type: CommandRun
title: TimeoutExpired no longer crashes command.dispatch handler
description: Verified patched handler returns JSON-RPC error 4019 instead of propagating subprocess timeout
resource: agentmemory://observation/obs_mtfaysyw_3ba22809e349
tags: ["TimeoutExpired exception handling", "JSON-RPC error response", "subprocess timeout", "command dispatch handler", "commandrun"]
timestamp: 2026-08-30T04:21:50.487472+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 7
confidence: 1
---
# Summary

A Python test verified that the patched command.dispatch handler no longer crashes when a subprocess times out. Instead of letting TimeoutExpired propagate, the handler now catches it and returns a structured JSON-RPC error (code 4019) advising the user to retry once any local model is resident. This confirms the bug fix for slow child processes is working.

## Facts
- Handler command.dispatch was tested with subprocess.run monkeypatched to raise subprocess.TimeoutExpired(cmd="optimize.py", timeout=120)
- Handler returned successfully with JSON-RPC error code 4019 and message about quick command timing out (>120s), suggesting retry when model is resident
- Test parameters: rid=42424, name="optimize", arg="search my redmine tickets", session_id=""
- Exit code 0, no crash occurred; previously TimeoutExpired would bubble up as an unhandled exception
- Execution duration 28.75 seconds, stdout 275 bytes
- Files involved: tui_gateway.server, tui_gateway.methods_tools, tools.environments.local, hermes_cli._subprocess_compat

## Concepts
- TimeoutExpired exception handling
- JSON-RPC error response
- subprocess timeout
- command dispatch handler

## Files
- `tui_gateway.server`
- `tui_gateway.methods_tools`
- `tools.environments.local`
- `hermes_cli._subprocess_compat`

_Importance: 7 · Confidence: 1_

---
type: Search
title: Search found gateway lifecycle guard functions
description: Searched lifecycle_guard.py for gateway_pid/SIGUSR1/kill patterns
resource: agentmemory://observation/obs_mx8zcq96_6e768d00d46d
tags: ["gateway lifecycle protection", "host interpreter kill detection", "command segment scanning", "search"]
timestamp: 2026-12-04T12:48:57.066916+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 6
confidence: 1
---
# Summary

A file search located the gateway lifecycle protection logic in lifecycle_guard.py. The matches reveal functions that detect and refuse kill commands targeting the gateway process or its host interpreter, including literal PID checks and substitution-body rescanning. This is security-critical guardrail code preventing self-termination of the agent gateway.

## Facts
- Tool: search_files on path /Users/davec/.hermes/hermes-agent/cron/lifecycle_guard.py
- Pattern matched: gateway_pid|SIGUSR1|USR1|def scan_gateway_lifecycle|def contains_host_interpreter_kill
- Found def contains_host_interpreter_kill at line 206: Branch E entrypoint detecting kill commands aimed at the interpreter image hosting the gateway
- Found def _targets_gateway_pid at line 989: checks if kill/taskkill/Stop-Process literal PID operand equals the gateway's own PID
- _INTERPRETER_IMAGE_RE matches python/pythonw executables; _HOST_INTERPRETER_NAME derived from sys.executable
- _targets_gateway_pid scans command segments and PID substitution bodies recursively up to _MAX_REFERENCED_SCRIPT_DEPTH
- Total search matches: 94 across grouped file paths

## Concepts
- gateway lifecycle protection
- host interpreter kill detection
- command segment scanning

## Files
- `/Users/davec/.hermes/hermes-agent/cron/lifecycle_guard.py`

_Importance: 6 · Confidence: 1_

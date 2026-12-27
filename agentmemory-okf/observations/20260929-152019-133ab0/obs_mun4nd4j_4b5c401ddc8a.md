---
type: Error
title: Terminal tool called with wrong parameter name
description: Used 'code' instead of 'command' for shell invocation
resource: agentmemory://observation/obs_mun4nd4j_4b5c401ddc8a
tags: ["terminal tool misuse", "parameter naming error", "error"]
timestamp: 2026-09-29T20:26:50.799160+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 1
confidence: 1
---
# Summary

The terminal tool was invoked with a 'code' parameter instead of the required 'command' parameter, causing the call to fail. The intended grep searched kanban_db_dispatch.py for worker argv builder definitions. No command output was produced.

## Facts
- Tool: terminal
- Parameter used: code
- Required parameter: command
- Attempted command: grep -n "_worker_argv\|_restart_safe_worker_argv\|def _worker" /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py | head -n 20

## Concepts
- terminal tool misuse
- parameter naming error

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 1 · Confidence: 1_

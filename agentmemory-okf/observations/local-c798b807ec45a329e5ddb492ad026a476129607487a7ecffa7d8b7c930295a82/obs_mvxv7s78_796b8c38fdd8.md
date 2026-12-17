---
type: Search
title: Search for session_busy occurrences
description: Grep session_busy across the hermes-agent codebase
resource: agentmemory://observation/obs_mvxv7s78_796b8c38fdd8
tags: ["error handling", "retry logic", "session management", "HTTP 409 Conflict", "session_busy", "search"]
timestamp: 2026-11-01T13:27:57.557180+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 5
confidence: 1
---
# Summary

The user searched for all references to 'session_busy' to understand how the system handles busy session states. The results show the error flows from the web server (409 error) through the gateway agent (retry logic) to the CLI and TUI.

## Facts
- The term 'session_busy' is used in UI components, tests, CLI commands, and gateway logic.
- In UI-TUI, it is checked in canonicalSessionCommands.ts and used in various test files.
- In hermes_cli, it is handled in gateway_agent.py, sessions_cmd.py, and web_server_sessions.py.
- The web server returns a 409 HTTPException with detail 'session_busy' when this state occurs.
- gateway_agent.py treats 'session_busy' as a retryable refusal/verdict.

## Concepts
- error handling
- retry logic
- session management
- HTTP 409 Conflict
- session_busy

## Files
- `ui-tui/src/app/slash/canonicalSessionCommands.ts`
- `hermes_cli/gateway_agent.py`
- `hermes_cli/web_server_sessions.py`
- `hermes_cli/sessions_cmd.py`

_Importance: 5 · Confidence: 1_

---
type: Search
title: Search for session.workspace.move usage
description: grep implementation details in hermes-agent repository
resource: agentmemory://observation/obs_mvuh682c_55cada98b477
tags: ["LSP-like session methods", "TUI gateway", "session.workspace.move", "method contract", "search"]
timestamp: 2026-10-30T04:31:31.662742+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

The user performed a recursive grep to identify where the "session.workspace.move" method is defined and utilized. This reveals the core implementation logic, its contract/schema, and existing test coverage within the TUI gateway.

## Facts
- The string "session.workspace.move" is used extensively in TUI gateway tests and server implementations.
- Key implementation files include tui_gateway/methods_session.py and tui_gateway/server.py.
- The method is defined with specific parameter types in tui_gateway/contracts/sessions.py using SessionWorkspaceMoveParams.
- Tests exist in tests/tui_gateway/test_tui_gateway_server.py and tests/tui_gateway/test_session_agent_cwd.py.

## Concepts
- LSP-like session methods
- TUI gateway
- session.workspace.move
- method contract

## Files
- `tui_gateway/methods_session.py`
- `tui_gateway/server.py`
- `tui_gateway/contracts/sessions.py`
- `tui_gateway/session_workdir.py`
- `tests/tui_gateway/test_tui_gateway_server.py`
- `tests/tui_gateway/test_session_agent_cwd.py`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Search for session.info usage in server.py
description: Grep results for session.info in tui_gateway/server.py
resource: agentmemory://observation/obs_msacqdl1_bc62d1c25bee
tags: ["session management", "RPC emission", "session.info", "workspace reconciliation", "commandrun"]
timestamp: 2026-08-01T12:32:43.329718+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 4
confidence: 1
---
# Summary

The user searched for occurrences of "session.info" in the TUI gateway server to understand how session metadata is emitted. The results reveal several patterns for extracting session info and emitting it via the _emit function, including special handling for settled sessions and workspace moves.

## Facts
- session.info is emitted via the _emit function in multiple locations.
- The helper function _session_info is used to construct the session info dictionary.
- There is a specific function _emit_settled_session_info at line 2369 for end-of-turn reconciliation.
- The logic involves reconciling the current working directory (cwd) before emitting info.

## Concepts
- session management
- RPC emission
- session.info
- workspace reconciliation

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_

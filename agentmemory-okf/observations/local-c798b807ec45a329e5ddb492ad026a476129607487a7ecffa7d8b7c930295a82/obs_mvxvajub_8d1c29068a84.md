---
type: CommandRun
title: Located SessionDB class and _profile_db function in codebase
description: Searched hermes-agent repository for SessionDB class definitions and _profile_db usage
resource: agentmemory://observation/obs_mvxvajub_8d1c29068a84
tags: ["Python class definition", "database session", "profile db", "commandrun"]
timestamp: 2026-11-01T13:30:06.696669+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 3
confidence: 1
---
# Summary

Ran grep commands to locate SessionDB class definitions across test files and the _profile_db function definition in tui_gateway/server.py. The search confirmed SessionDB appears as a test mock/class in two test files, while _profile_db is implemented in the server module with optional params dict and keyword-only writer flag.

## Facts
- class SessionDB found in tests/tui_gateway/test_tui_gateway_server.py line 10713
- class SessionDB(SessionSearchMixin, SessionSchemaMixin) found in tests/hermes_state/test_no_locked_readers_gate.py line 21
- def _profile_db(params: dict | None = None, *, writer: bool = False) defined in tui_gateway/server.py line 378

## Concepts
- Python class definition
- database session
- profile db

## Files
- `tests/tui_gateway/test_tui_gateway_server.py`
- `tests/hermes_state/test_no_locked_readers_gate.py`
- `tui_gateway/server.py`

_Importance: 3 · Confidence: 1_

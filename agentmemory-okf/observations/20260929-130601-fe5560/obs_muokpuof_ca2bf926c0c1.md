---
type: CommandRun
title: Debug pytest for tui_gateway server fails on missing pydantic_core
description: Ran _dbg_test.py to inspect session.create and prompt.submit frames in hermes-agent
resource: agentmemory://observation/obs_muokpuof_ca2bf926c0c1
tags: ["pytest debug test", "pydantic_core missing compiled extension", "monkeypatching server internals", "tui_gateway server handle_request", "commandrun"]
timestamp: 2026-09-30T20:44:26.892275+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Created and executed a temporary pytest debug test to capture tui_gateway server events (session.create, prompt.submit) and database rows, but collection was interrupted because the pydantic_core compiled extension _pydantic_core is missing in the Python 3.14 virtual environment, preventing the server module from being imported at all. This indicates a broken pydantic/pydantic_core installation in the target venv rather than a test logic failure.

## Facts
- Wrote debug test file at /Users/davec/.hermes/hermes-agent/tests/tui_gateway/_dbg_test.py
- Test monkeypatches server._get_db, _schedule_agent_build, _schedule_session_cap_enforcement, _register_session_cwd, and server._emit to capture frames
- Test calls server.handle_request for session.create (desktop, cols=96) then prompt.submit with text "!echo hello-bang"
- Pytest collection failed: ModuleNotFoundError: No module named 'pydantic_core._pydantic_core'
- Import chain: server -> tui_gateway.contracts.registry -> billing_delegation_pets -> pydantic -> pydantic_core._pydantic_core
- Environment is Python 3.14 venv at ../installs/977a2b64e85cdb79/environments/19ec23bd331c4f55a444aa2ba4fad79b/venv
- Exit code 0 (subprocess wrapper), but pytest itself errored during collection, no tests ran

## Concepts
- pytest debug test
- pydantic_core missing compiled extension
- monkeypatching server internals
- tui_gateway server handle_request

## Files
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/_dbg_test.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/__init__.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/billing_delegation_pets.py`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Searched codebase for projects.set_active usage
description: grep in ~/.hermes/hermes-agent tui_gateway directory
resource: agentmemory://observation/obs_mxw01or1_558db8f86ca9
tags: ["RPC method registration", "Python code search", "projects.set_active", "tui_gateway", "commandrun"]
timestamp: 2026-12-20T15:27:03.565279+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 4
confidence: 1
---
# Summary

Ran a terminal grep to locate all references to projects.set_active in the Hermes agent codebase. The search found the RPC method registration, contract definition, database call implementation, session integration, and test coverage, establishing where active project switching is wired across contracts, methods, and tests.

## Facts
- Command searched for "projects.set_active" across all .py files and "set_active" references within tui_gateway/
- Found projects.set_active registered in tui_gateway/methods_projects.py:123 via @_projects_method decorator
- Contract defined in tui_gateway/contracts/projects_pets.py:147 with ProjectsSetActiveParams and ActiveIdResult
- Implementation calls pdb.set_active(conn, ...) in tui_gateway/methods_projects.py:103 and :125
- Session module references _set_active in tui_gateway/methods_session.py:1498 and :1503
- Test coverage exists in ./.kilo/worktrees/foil-mailman/tests/tui_gateway/test_projects_rpc.py:59
- Server stub at ./.kilo/worktrees/foil-mailman/tui_gateway/server.py:12865
- Command completed successfully with exit_code 0 and duration 10618 ms

## Concepts
- RPC method registration
- Python code search
- projects.set_active
- tui_gateway

## Files
- `tui_gateway/methods_projects.py`
- `tui_gateway/contracts/projects_pets.py`
- `tui_gateway/methods_session.py`
- `./.kilo/worktrees/foil-mailman/tests/tui_gateway/test_projects_rpc.py`
- `./.kilo/worktrees/foil-mailman/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_

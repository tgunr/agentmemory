---
type: CommandRun
title: Search for repo discovery methods and inspect failing tests
description: Investigating project repository management and RPC testing
resource: agentmemory://observation/obs_mwgxx4c0_a02f418bf6aa
tags: ["RPC methods", "repository discovery", "profile management", "pytest", "session database", "commandrun"]
timestamp: 2026-11-14T21:51:16.268676+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 5
confidence: 1
---
# Summary

The user searched for repository-related RPC methods and inspected the source code of specific tests in 'tests/tui_gateway/test_projects_rpc.py'. This is part of debugging project/repository management logic within the TUI gateway.

## Facts
- Grep identified 'record_repos' and 'discover_repos' in tui_gateway/methods_config.py, tui_gateway/server.py, tui_gateway/contracts/projects_pets.py, and tui_gateway/methods_projects.py
- Failing test 'test_projects_without_a_profile_stay_on_the_launch_home' verifies that unknown profiles fail closed with FileNotFoundError
- Test 'test_projects_tree_leaves_messaging_sessions_to_their_own_section' involves SessionDB and project tree hierarchy

## Concepts
- RPC methods
- repository discovery
- profile management
- pytest
- session database

## Files
- `tui_gateway/methods_config.py`
- `tui_gateway/server.py`
- `tui_gateway/contracts/projects_pets.py`
- `tui_gateway/methods_projects.py`
- `tests/tui_gateway/test_projects_rpc.py`

_Importance: 5 · Confidence: 1_

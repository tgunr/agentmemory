---
type: CommandRun
title: Test failure: repos not cached for requested profile's projects DB
description: Running tests/tui_gateway/test_projects_rpc.py via Hermes test runner
resource: agentmemory://observation/obs_mwgxwwg0_c6b84fe85edb
tags: ["pytest", "profile-scoped repository caching", "TUI gateway RPC projects.record_repos", "commandrun"]
timestamp: 2026-11-14T21:51:06.045365+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 5
confidence: 1
---
# Summary

A targeted pytest run in the Hermes Agent repo failed because recording repos to a profile's projects DB did not persist cached repo labels for the launch profile, even though discover_repos returned correct per-profile results. The test records repos for launch and coder profiles, then asserts _cached_repo_labels(launch_home) returns ["launch"], but it returns an empty list. This indicates a profile-scoping bug in repo caching or DB write path.

## Facts
- Command: scripts/run_tests.sh tests/tui_gateway/test_projects_rpc.py -q --tb=long -k record_repos_writes_to_the_requested_profiles_projects_db
- Test environment: Hermes Agent at /Users/davec/.hermes/hermes-agent, Python 3.14, uv 0.13.5
- Test test_record_repos_writes_to_the_requested_profiles_projects_db failed with AssertionError at line 748
- Assertion _cached_repo_labels(launch_home) == ["launch"] failed: got [] instead of ["launch"]
- projects.record_repos was called for both launch and coder profiles, then projects.discover_repos returned correct labels per profile
- 1 failed, 28 deselected in 0.79s; parallel runner with 10 workers

## Concepts
- pytest
- profile-scoped repository caching
- TUI gateway RPC projects.record_repos

## Files
- `tests/tui_gateway/test_projects_rpc.py`

_Importance: 5 · Confidence: 1_

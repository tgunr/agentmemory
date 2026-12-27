---
type: CommandRun
title: Inspected tests/tui_gateway/test_projects_rpc.py history and helpers
description: Terminal command: git log plus sed/grep reads of the test file
resource: agentmemory://observation/obs_mwgxwzwf_127f29760529
tags: ["JSON-RPC server method testing", "pytest autouse fixture monkeypatching git_probe.run_git", "profile-scoped projects.db reads", "repo label cache assertions", "commandrun"]
timestamp: 2026-11-14T21:51:10.525203+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 4
confidence: 1
---
# Summary

Ran git log and targeted reads on tests/tui_gateway/test_projects_rpc.py to understand recent changes and test helpers for the projects JSON-RPC methods on the tui_gateway server. The output shows the file tests project discovery/profile scoping with a mocked git probe fixture to keep tests fast, and a disk-reading helper for asserting cached repo labels.

## Facts
- Recent commits touching the file: ba5f851fc1 feat(desktop): archive Projects from the sidebar..., 48f512784b test(projects): drop the source-reading parity test, 2bf6099f0d fix(desktop): keep messaging-platform sessions out of the Projects Home bucket
- File contains a _fast_git_probe autouse fixture that monkeypatches git_probe.run_git to a cheap .git-directory walk, avoiding real git subprocesses that made tests take 10-80s
- Helper _cached_repo_labels(home: Path) at line 610 reads labels straight off disk from home/projects.db via hermes_cli.projects_db.list_discovered_repos
- Tests cover profile-scoped project reads (test_projects_reads_are_scoped_to_the_requested_profile at line 618) and launch-home default behavior (test_projects_without_a_profile_stay_on_the_launch_home at line 752)
- Call helper _call(method, params) invokes server._methods[method] directly and asserts no error in response

## Concepts
- JSON-RPC server method testing
- pytest autouse fixture monkeypatching git_probe.run_git
- profile-scoped projects.db reads
- repo label cache assertions

## Files
- `tests/tui_gateway/test_projects_rpc.py`

_Importance: 4 · Confidence: 1_

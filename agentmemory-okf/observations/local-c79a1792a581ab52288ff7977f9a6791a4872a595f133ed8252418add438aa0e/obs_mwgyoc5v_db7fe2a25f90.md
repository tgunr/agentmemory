---
type: CommandRun
title: Listed launch and kanban test files across test directories
description: Searched tests/hermes_cli for launch tests and tests/cron, tests/gateway for kanban/launch tests
resource: agentmemory://observation/obs_mwgyoc5v_db7fe2a25f90
tags: ["test discovery", "launch tests", "kanban tests", "grep pattern matching", "commandrun"]
timestamp: 2026-11-14T22:12:26.127652+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 2
confidence: 1
---
# Summary

Ran a terminal command to discover test files related to launching and kanban functionality across multiple test directories. The search returned 56 launch-related test files in tests/hermes_cli and several kanban test files, indicating extensive test coverage for launcher, gateway launch, lifecycle, and kanban auto-decomposition features.

## Facts
- Command searched tests/hermes_cli for files matching 'launch' (case-insensitive)
- Command searched tests/cron and tests/gateway for files matching 'kanban' or 'launch'
- Found 56 launch-related test files in tests/hermes_cli, including test_launch.py, test_relaunch.py, test_gateway_launch_lifetime.py, test_webapp_launch.py, test_launchd_plist_guard.py
- Found kanban-related test files in tests/cron/tests/gateway, including test_cron_kanban_env_isolation.py, test_kanban_auto_decompose_live.py, test_kanban_notifier.py, test_kanban_finite_admission.py
- Exit code was 0 with no errors

## Concepts
- test discovery
- launch tests
- kanban tests
- grep pattern matching

## Files
- `tests/hermes_cli`
- `tests/cron`
- `tests/gateway`

_Importance: 2 · Confidence: 1_

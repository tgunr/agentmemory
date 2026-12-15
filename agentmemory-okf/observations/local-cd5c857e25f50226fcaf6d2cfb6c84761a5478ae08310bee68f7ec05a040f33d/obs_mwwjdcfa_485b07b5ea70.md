---
type: CommandRun
title: Run targeted project-related tests
description: Executing pytest via run_tests.sh for hermes_cli and tui_gateway
resource: agentmemory://observation/obs_mwwjdcfa_485b07b5ea70
tags: ["integration testing", "pytest", "TUI gateway", "Hermes CLI", "commandrun"]
timestamp: 2026-11-25T19:48:17.830287+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 4
confidence: 1
---
# Summary

The agent ran a subset of the test suite focusing on 'project' related functionality across the hermes_cli and tui_gateway components. All visible tests passed, confirming no regressions in the targeted areas.

## Facts
- Command executed: scripts/run_tests.sh tests/hermes_cli/test_projects_db.py tests/tui_gateway/test_projects_rpc.py tests/tui_gateway/ -k project
- All tested files in the output passed successfully
- Tested modules include: hermes_cli/test_projects_db.py, tui_gateway/test_billing_rpc.py, and various tui_gateway components

## Concepts
- integration testing
- pytest
- TUI gateway
- Hermes CLI

## Files
- `scripts/run_tests.sh`
- `tests/hermes_cli/test_projects_db.py`
- `tests/tui_gateway/test_projects_rpc.py`

_Importance: 4 · Confidence: 1_

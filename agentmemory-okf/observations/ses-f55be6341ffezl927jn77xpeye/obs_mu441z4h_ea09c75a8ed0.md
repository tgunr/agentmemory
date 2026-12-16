---
type: CommandRun
title: Run Hermes and Gateway test suite
description: Executing multiple test files via shell script
resource: agentmemory://observation/obs_mu441z4h_ea09c75a8ed0
tags: ["parallel test execution", "integration testing", "e2e testing", "gateway dispatch", "commandrun"]
timestamp: 2026-09-16T13:02:35.533Z
source: agentmemory
session_id: ses_f55be6341ffezL927JN77XPEYe
importance: 5
confidence: 0.9
---
# Summary

The user initiated a targeted test run using the scripts/run_tests.sh script. This execution covers several critical components including the CLI, gateway dispatch logic, TUI server, and end-to-end platform commands.

## Facts
- Environment variable HERMES_TEST_WORKERS is set to 4
- Tests cover hermes_cli, gateway command dispatch, tui_gateway subprocess encoding/server, and e2e platform commands

## Concepts
- parallel test execution
- integration testing
- e2e testing
- gateway dispatch

## Files
- `scripts/run_tests.sh`
- `tests/hermes_cli/test_quick_commands.py`
- `tests/gateway/test_slash_access_dispatch.py`
- `tests/gateway/test_gateway_command_dispatch_minimal.py`
- `tests/tui_gateway/test_subprocess_encoding.py`
- `tests/tui_gateway/test_tui_gateway_server.py`
- `tests/e2e/test_platform_commands.py`

_Importance: 5 · Confidence: 0.9_

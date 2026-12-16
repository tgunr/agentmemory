---
type: CommandRun
title: Run targeted test suite
description: Executing specific test cases using pytest via shell script
resource: agentmemory://observation/obs_mu43vji4_b3991ae65db2
tags: ["pytest filtering", "integration testing", "subprocess encoding", "CLI command dispatch", "commandrun"]
timestamp: 2026-09-16T12:57:35.353Z
source: agentmemory
session_id: ses_f55be6341ffezL927JN77XPEYe
importance: 4
confidence: 1
---
# Summary

The agent is running a subset of tests focused on quick commands, slash access dispatch, subprocess encoding, and TUI gateway server functionality. This is likely part of a validation step for CLI and gateway command processing.

## Facts
- HERMES_TEST_WORKERS set to 4
- Testing hermes_cli, gateway, and tui_gateway components
- Filtered by keywords: 'quick_command' or 'command_dispatch_exec_nonzero'

## Concepts
- pytest filtering
- integration testing
- subprocess encoding
- CLI command dispatch

## Files
- `scripts/run_tests.sh`
- `tests/hermes_cli/test_quick_commands.py`
- `tests/gateway/test_slash_access_dispatch.py`
- `tests/tui_gateway/test_subprocess_encoding.py`
- `tests/tui_gateway/test_tui_gateway_server.py`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Run specific hermes_cli test
description: Executing test_exec_command_substitutes_arguments via bash
resource: agentmemory://observation/obs_mww5z4i2_ae2606fab8e2
tags: ["unit testing", "CLI argument substitution", "hermes_cli", "commandrun"]
timestamp: 2026-11-25T13:33:19.370Z
source: agentmemory
session_id: ses_dee01c6c6ffeNHhKai1yCGsfw7
importance: 4
confidence: 0.9
---
# Summary

The agent is running a targeted test case within the hermes_cli suite to verify that execution commands correctly substitute arguments. This is part of the testing phase for the CLI component.

## Facts
- Command: scripts/run_tests.sh tests/hermes_cli/test_quick_commands.py -k test_exec_command_substitutes_arguments
- Target test: test_exec_command_substitutes_arguments

## Concepts
- unit testing
- CLI argument substitution
- hermes_cli

## Files
- `scripts/run_tests.sh`
- `tests/hermes_cli/test_quick_commands.py`

_Importance: 4 · Confidence: 0.9_

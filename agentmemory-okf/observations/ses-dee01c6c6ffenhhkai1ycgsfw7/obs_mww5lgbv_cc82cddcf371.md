---
type: CommandRun
title: Run Hermes CLI quick command tests
description: Executing test suite via bash script
resource: agentmemory://observation/obs_mww5lgbv_cc82cddcf371
tags: ["CLI testing", "Python testing", "Hermes CLI", "commandrun"]
timestamp: 2026-11-25T13:22:41.515Z
source: agentmemory
session_id: ses_dee01c6c6ffeNHhKai1yCGsfw7
importance: 4
confidence: 0.9
---
# Summary

The agent is running a specific subset of Python tests for the Hermes CLI using a custom shell script wrapper. This is likely to verify functionality of quick commands and marked home quick commands.

## Facts
- Command: scripts/run_tests.sh tests/hermes_cli/test_quick_commands.py tests/hermes_cli/test_marked_home_quick_commands.py
- Target tests: test_quick_commands.py and test_marked_home_quick_commands.py

## Concepts
- CLI testing
- Python testing
- Hermes CLI

## Files
- `scripts/run_tests.sh`
- `tests/hermes_cli/test_quick_commands.py`
- `tests/hermes_cli/test_marked_home_quick_commands.py`

_Importance: 4 · Confidence: 0.9_

---
type: CommandRun
title: Run specific TUI Gateway RPC tests
description: Executing pytest via shell script
resource: agentmemory://observation/obs_mwwbqjum_a7dab3270f69
tags: ["RPC scoping", "TUI gateway", "Pytest", "Access control", "commandrun"]
timestamp: 2026-11-25T16:14:37.054Z
source: agentmemory
session_id: ses_dee01c6c6ffeNHhKai1yCGsfw7
importance: 4
confidence: 0.9
---
# Summary

The agent is running a specific test case in the TUI gateway component to verify that project reads are correctly scoped to the requested profile. This is likely part of a regression check or feature validation for RPC security/scoping.

## Facts
- Command: scripts/run_tests.sh tests/tui_gateway/test_projects_rpc.py -k projects_reads_are_scoped_to_the_requested_profile
- Target test: projects_reads_are_scoped_to_the_requested_profile

## Concepts
- RPC scoping
- TUI gateway
- Pytest
- Access control

## Files
- `scripts/run_tests.sh`
- `tests/tui_gateway/test_projects_rpc.py`

_Importance: 4 · Confidence: 0.9_

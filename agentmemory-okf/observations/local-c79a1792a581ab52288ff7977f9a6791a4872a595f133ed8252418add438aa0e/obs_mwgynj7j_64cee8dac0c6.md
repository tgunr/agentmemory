---
type: CommandRun
title: Ruff lint check failed: command not found
description: Attempted to lint three Python files in the hermes-agent repo, but ruff is not installed or not on PATH
resource: agentmemory://observation/obs_mwgynj7j_64cee8dac0c6
tags: ["ruff static analysis", "Python linting", "command not found", "PATH environment", "commandrun"]
timestamp: 2026-11-14T22:11:48.604232+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 2
confidence: 1
---
# Summary

The agent tried to run Ruff static checks over three Python files to catch lint issues. The command failed immediately because the ruff binary was unavailable in the environment, meaning no analysis results were returned. This should be retried after installing or activating Ruff, or using an equivalent lint command.

## Facts
- Command was run from /Users/davec/.hermes/hermes-agent and invoked ruff check on gateway/session_controls.py, tests/tui_gateway/test_projects_rpc.py, and hermes_cli/config_defaults.py.
- Shell reported "/opt/homebrew/bin/bash: line 5: ruff: command not found".
- The tool returned exit_code 0 even though the command failed, so the result does not indicate a successful lint run.
- No lint findings were produced because ruff could not be executed.

## Concepts
- ruff static analysis
- Python linting
- command not found
- PATH environment

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/session_controls.py`
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_projects_rpc.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`

_Importance: 2 · Confidence: 1_

---
type: CommandRun
title: Matrix verification reveals missing yaml module across all environments
description: Ran /tmp/hermes-verify-matrix.py across four Python venvs
resource: agentmemory://observation/obs_muupxeeg_ca7dcd3858e0
tags: ["Python virtual environment", "PyYAML module", "ModuleNotFoundError", "依赖验证", "commandrun"]
timestamp: 2026-10-05T03:56:54.181819+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A dependency matrix verification script was executed across four Python virtual environments associated with the Hermes project. The yaml+agent profile consistently fails in every environment because the PyYAML module is not installed, while the agent-only profile passes everywhere. This indicates a missing yaml dependency that must be added to all Hermes-related Python environments.

## Facts
- Command: /Users/davec/.venv/bin/python3 /tmp/hermes-verify-matrix.py
- Four environments tested: plist /Users/davec/.venv, agent venv (0.21.5), webui .venv, hermes runtime 3.14
- Two profiles tested per environment: yaml+agent and agent-only
- All yaml+agent tests failed with rc=1 and ModuleNotFoundError: No module named 'yaml'
- All agent-only tests passed with rc=0
- Terminal command exit code was 0

## Concepts
- Python virtual environment
- PyYAML module
- ModuleNotFoundError
- 依赖验证

## Files
- `/tmp/hermes-verify-matrix.py`

_Importance: 5 · Confidence: 1_

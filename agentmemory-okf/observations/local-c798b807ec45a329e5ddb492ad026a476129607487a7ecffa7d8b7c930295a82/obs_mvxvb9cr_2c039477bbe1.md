---
type: discovery
title: Located hermes_state_registry.py in agent directory
description: Terminal exploration of ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mvxvb9cr_2c039477bbe1
tags: ["state registry", "Python bytecode cache", "project directory exploration", "hermes agent", "discovery"]
timestamp: 2026-11-01T13:30:39.768801+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 3
confidence: 1
---
# Summary

The agent explored the ~/.hermes/hermes-agent directory to locate state registry files. It found hermes_state_registry.py in the project root alongside its compiled bytecode in __pycache__, indicating the file is part of the active Python project. The directory contains agent infrastructure including cli.py, batch_runner.py, Docker configuration, and multilingual documentation.

## Facts
- Working directory: ~/.hermes/hermes-agent
- hermes_state_registry.py exists in the project root
- Compiled bytecode exists at __pycache__/hermes_state_registry.cpython-314.pyc (Python 3.14)
- Directory contains agent infrastructure: agent/, apps/, cli.py, batch_runner.py, docker-compose.yml
- find command confirmed ./hermes_state_registry.py and ./__pycache__/hermes_state_registry.cpython-314.pyc

## Concepts
- state registry
- Python bytecode cache
- project directory exploration
- hermes agent

## Files
- `~/.hermes/hermes-agent/hermes_state_registry.py`
- `~/.hermes/hermes-agent/__pycache__/hermes_state_registry.cpython-314.pyc`

_Importance: 3 · Confidence: 1_

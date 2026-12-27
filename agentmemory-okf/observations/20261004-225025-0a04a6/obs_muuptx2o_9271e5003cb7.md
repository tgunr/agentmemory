---
type: file_write
title: Wrote yaml module shadowing diagnostic script
description: Created /tmp/hermes-verify-shadow.py to investigate PyYAML import resolution
resource: agentmemory://observation/obs_muuptx2o_9271e5003cb7
tags: ["Python module shadowing", "PyYAML import resolution", "PYTHONPATH", "sys.path", "file_write"]
timestamp: 2026-10-05T03:54:11.758640+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A diagnostic Python script was written to /tmp to investigate whether files or directories in the Hermes agent directory shadow the PyYAML module. It enumerates yaml-named entries, resolves the yaml import spec with PYTHONPATH pointing to the agent directory, checks for sitecustomize.py interference, and validates the import through a subprocess using the project virtualenv Python.

## Facts
- Wrote 1671 bytes to /tmp/hermes-verify-shadow.py (resolved as /private/tmp/hermes-verify-shadow.py)
- Script targets AGENT_DIR = /Users/davec/.hermes/hermes-agent
- Script walks AGENT_DIR excluding .git, venv, .hermes-runtime, __pycache__, node_modules to find entries starting with "yaml"
- Script tests yaml import via importlib.util.find_spec with PYTHONPATH set to AGENT_DIR using /Users/davec/.venv/bin/python3
- Script checks for sitecustomize.py trap and verifies yaml import via a temporary script file
- Lint status ok, dirs_created true, verified true

## Concepts
- Python module shadowing
- PyYAML import resolution
- PYTHONPATH
- sys.path

## Files
- `/tmp/hermes-verify-shadow.py`

_Importance: 5 · Confidence: 1_

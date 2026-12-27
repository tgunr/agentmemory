---
type: CommandRun
title: Debug script fails due to missing ruamel.yaml module
description: hermes-agent _dbg_bang.py import chain broken by missing dependency
resource: agentmemory://observation/obs_muokpg8k_593f07fef314
tags: ["Python dependency management", "missing module", "import chain", "virtual environment", "PYTHONPATH", "commandrun"]
timestamp: 2026-09-30T20:44:08.178731+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A debug Python script was run to diagnose import failures in the hermes-agent project. The script failed at import time because ruamel.yaml is not installed in the project's .venv environment. The failing import chain runs from agent/credential_pool.py through hermes_cli/config.py to hermes_yaml.py, indicating a missing dependency rather than a code logic error, and may explain why imports work under pytest but fail via direct python execution.

## Facts
- Executed /Users/davec/.hermes/hermes-agent/.venv/bin/python _dbg_bang.py with PYTHONPATH set to /Users/davec/.hermes/hermes-agent
- Traceback: agent/credential_pool.py line 21 imports hermes_cli.config
- hermes_cli/config.py line 34 imports hermes_yaml as yaml
- hermes_yaml.py line 10 imports ruamel.yaml, raising ModuleNotFoundError: No module named 'ruamel'
- Captured 458 bytes of stdout, exit_code 0, duration 1.25s
- Suspected cause: ruamel.yaml not installed in .venv, or pytest conftest modifies sys.path/cwd differently than direct python execution

## Concepts
- Python dependency management
- missing module
- import chain
- virtual environment
- PYTHONPATH

## Files
- `/Users/davec/.hermes/hermes-agent/_dbg_bang.py`
- `/Users/davec/.hermes/hermes-agent/agent/credential_pool.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`
- `/Users/davec/.hermes/hermes-agent/hermes_yaml.py`

_Importance: 5 · Confidence: 1_

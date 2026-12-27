---
type: CommandRun
title: Python environment matrix verification via hermes-interp-matrix.sh
description: Ran interpreter compatibility check across multiple virtual environments
resource: agentmemory://observation/obs_muuq9hpz_d0387be557e5
tags: ["Python virtual environments", "yaml module dependency", "interpreter compatibility matrix", "venv site-packages", "commandrun"]
timestamp: 2026-10-05T04:06:18.356064+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

Executed a shell script to verify Python interpreter compatibility across multiple virtual environments on macOS. Results show inconsistent dependency availability: yaml is missing in most Hermes-related environments but present in the webui environment, while run_agent is present in Hermes agent environments but missing elsewhere. The gate verification script fails due to the missing yaml module in environments where it is expected.

## Facts
- Command: chmod +x /tmp/hermes-interp-matrix.sh && /tmp/hermes-interp-matrix.sh
- Results written to /tmp/hermes-interp-results.txt
- Tested environments: plist-current, agent-venv-3.11, webui-local-venv-3.11, pyenv-3.13.2-base
- yaml module missing (FAILED) in plist-current, agent-venv-3.11, pyenv-3.13.2-base
- yaml module OK in webui-local-venv-3.11 at /Users/davec/hermes-webui/.venv/lib/python3.11/site-packages/yaml/__init__.py
- run_agent OK in plist-current and agent-venv-3.11
- run_agent FAILED in webui-local-venv-3.11 and pyenv-3.13.2-base
- Gate script /tmp/hermes-verify-combo.py fails with ModuleNotFoundError: No module named 'yaml'
- Python versions range from 3.11.11 to 3.14.7 across tested environments

## Concepts
- Python virtual environments
- yaml module dependency
- interpreter compatibility matrix
- venv site-packages

## Files
- `/tmp/hermes-interp-matrix.sh`
- `/tmp/hermes-interp-results.txt`
- `/tmp/hermes-verify-combo.py`
- `/Users/davec/hermes-webui/.venv/lib/python3.11/site-packages/yaml/__init__.py`

_Importance: 5 · Confidence: 1_

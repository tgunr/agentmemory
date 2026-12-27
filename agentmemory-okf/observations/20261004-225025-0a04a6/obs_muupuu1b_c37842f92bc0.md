---
type: CommandRun
title: Hermes verify bisect reveals yaml import failure in bootstrap context
description: Ran /tmp/hermes-verify-bisect.py with venv python3
resource: agentmemory://observation/obs_muupuu1b_c37842f92bc0
tags: ["Python module import", "sys.path manipulation", "venv", "ModuleNotFoundError", "bisect debugging", "Python bootstrap", "commandrun"]
timestamp: 2026-10-05T03:54:54.476195+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

The bisect verification shows an inconsistent Python import state where yaml imports fine in isolation but fails when the bootstrap script's exact import sequence runs. This points to a sys.path or environment isolation problem in the Hermes agent bootstrap rather than a missing package. The exit code was masked by piping through head, so the command's true failure status is hidden.

## Facts
- Case A: standalone `import yaml` succeeds (rc=0)
- Case B: bootstrap exact script (`import yaml` then `from run_agent import AIAgent`) fails with ModuleNotFoundError: No module named 'yaml' (rc=1)
- Case C: `run_agent` import only succeeds (rc=0)
- Case D: yaml module file loads successfully from `/Users/davec/.venv/lib/python3.13/site-packages/yaml/__init__.py`
- Bootstrap script inserts `/Users/davec/.hermes/hermes-agent` into sys.path before importing run_agent
- `/Users/davec/.venv/bin/python3` is a real Mach-O binary, not a wrapper; real interpreter is `/Users/davec/.pyenv/versions/3.13.2/bin/python3.13`
- Pipeline exit_code 0 is from `head`, not the python script; run must be treated as FAILED

## Concepts
- Python module import
- sys.path manipulation
- venv
- ModuleNotFoundError
- bisect debugging
- Python bootstrap

## Files
- `/tmp/hermes-verify-bisect.py`
- `/Users/davec/.venv/bin/python3`
- `/Users/davec/.pyenv/versions/3.13.2/bin/python3.13`
- `/Users/davec/.hermes/hermes-agent/run_agent.py`

_Importance: 5 · Confidence: 1_

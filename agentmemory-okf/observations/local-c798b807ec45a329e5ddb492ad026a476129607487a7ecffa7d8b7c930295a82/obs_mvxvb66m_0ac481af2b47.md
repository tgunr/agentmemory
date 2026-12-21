---
type: CommandRun
title: Python verify script fails: missing hermes_state_registry module
description: ModuleNotFoundError running /tmp/hermes-verify-move.py in ~/.hermes/hermes-agent venv
resource: agentmemory://observation/obs_mvxvb66m_0ac481af2b47
tags: ["Python module import error", "virtual environment dependency missing", "pipeline exit code masking", "commandrun"]
timestamp: 2026-11-01T13:30:35.658903+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 5
confidence: 1
---
# Summary

The verification script failed because the hermes_state_registry module is not importable in the project's virtual environment. The pipeline masked the true failure since exit_code 0 came from tail, not Python, so the command must be re-run without piping to confirm the actual exit code.

## Facts
- Script /tmp/hermes-verify-move.py line 11 raised ModuleNotFoundError: No module named 'hermes_state_registry'
- Command ran in ~/.hermes/hermes-agent using .venv/bin/python with timeout 90
- Reported exit_code 0 belongs to tail pipeline, not the Python script; treat run as FAILED
- Must re-run without pipe to obtain real exit code and full output

## Concepts
- Python module import error
- virtual environment dependency missing
- pipeline exit code masking

## Files
- `/tmp/hermes-verify-move.py`
- `~/.hermes/hermes-agent/.venv/bin/python`

_Importance: 5 · Confidence: 1_

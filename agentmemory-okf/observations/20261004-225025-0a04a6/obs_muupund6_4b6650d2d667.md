---
type: file_write
title: Wrote Python bisection diagnostic script to /tmp/hermes-verify-bisect.py
description: Post-tool-call observation from write_file hook
resource: agentmemory://observation/obs_muupund6_4b6650d2d667
tags: ["Python import diagnostics", "PYTHONPATH environment variable", "subprocess verification script", "import yaml", "run_agent AIAgent import", "file_write"]
timestamp: 2026-10-05T03:54:45.832134+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A diagnostic Python script was created to bisect an import issue involving yaml and run_agent.AIAgent. It exercises multiple invocation styles (-c snippets vs script file) with a controlled PYTHONPATH, captures subprocess output, and probes whether the target Python interpreter is a real binary or a wrapper. This matters for debugging environment/path-related import failures in the Hermes agent setup.

## Facts
- Script written to /tmp/hermes-verify-bisect.py (resolved: /private/tmp/hermes-verify-bisect.py)
- 1217 bytes written; directories were created; file verified; lint status ok
- Script tests four import cases under PYTHONPATH=/Users/davec/.hermes/hermes-agent using /Users/davec/.venv/bin/python3
- Cases A-C use python -c with import yaml and/or from run_agent import AIAgent; case D runs /tmp/hermes-verify-yaml.py
- Script captures stdout/stderr, prints return codes, and inspects whether PY is a real binary or wrapper via first 400 bytes and sys._base_executable

## Concepts
- Python import diagnostics
- PYTHONPATH environment variable
- subprocess verification script
- import yaml
- run_agent AIAgent import

## Files
- `/tmp/hermes-verify-bisect.py`
- `/private/tmp/hermes-verify-bisect.py`
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.venv/bin/python3`

_Importance: 5 · Confidence: 1_

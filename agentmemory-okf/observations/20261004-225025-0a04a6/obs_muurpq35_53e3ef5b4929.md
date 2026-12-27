---
type: CommandRun
title: Diagnose Python yaml import failure across venv and pyenv interpreters
description: execute_code via hermes_tools.terminal comparing -c vs script file forms
resource: agentmemory://observation/obs_muurpq35_53e3ef5b4929
tags: ["Python module import", "Mach-O executable", "PYTHONPATH environment variable", "venv", "pyenv", "commandrun"]
timestamp: 2026-10-05T04:46:55.311486+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

Ran terminal commands to inspect a suspicious Python executable and compare `-c` versus script-file import behavior for two Python 3.13.2 interpreters. The venv python is a Mach-O arm64 binary, and neither interpreter can import the yaml module regardless of invocation form or PYTHONPATH setting, ruling out `-c` as the trigger for the import failure.

## Facts
- /Users/davec/.venv/bin/python is a Mach-O 64-bit arm64 executable (magic cffa edfe), not a text script
- Both /Users/davec/.venv/bin/python3 and /Users/davec/.pyenv/versions/3.13.2/bin/python3.13 report Python 3.13.2
- Importing yaml fails with ModuleNotFoundError in both -c and script-file forms for both interpreters, even with PYTHONPATH=/Users/davec/.hermes/hermes-agent
- Test child script /tmp/hermes-c-vs-file.py written with "import yaml\nfrom run_agent import AIAgent\nprint('PASS')\n"
- head -c 60 of the venv python binary produced "tr: Illegal byte sequence" confirming binary content

## Concepts
- Python module import
- Mach-O executable
- PYTHONPATH environment variable
- venv
- pyenv

## Files
- `/Users/davec/.venv/bin/python`
- `/Users/davec/.venv/bin/python3`
- `/Users/davec/.pyenv/versions/3.13.2/bin/python3.13`
- `/tmp/hermes-c-vs-file.py`
- `/Users/davec/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_

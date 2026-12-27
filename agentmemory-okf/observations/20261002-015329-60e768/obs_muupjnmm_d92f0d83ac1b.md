---
type: CommandRun
title: qc-seven.py fails on Python 3.9 due to missing sys.stdlib_module_names
description: Ran /usr/bin/python3 /tmp/qc-seven.py; script crashed before completing static-facts analysis
resource: agentmemory://observation/obs_muupjnmm_d92f0d83ac1b
tags: ["Python version compatibility", "sys.stdlib_module_names", "interpreter selection", "commandrun"]
timestamp: 2026-10-05T03:46:12.955085+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

The qc-seven.py QC script was executed against the system Python 3.9.6 and crashed at line 111 because sys.stdlib_module_names does not exist in Python 3.9 (introduced in 3.10). The script was intended to print interpreter information and a static-facts compatibility matrix but aborted before completing. Newer interpreters (3.11+, 3.13, 3.14) are available on the system and would likely avoid this error.

## Facts
- Command: /usr/bin/python3 /tmp/qc-seven.py with 600s timeout
- Error: AttributeError: module 'sys' has no attribute 'stdlib_module_names' at /tmp/qc-seven.py line 111 in analyze()
- sys.stdlib_module_names was added in Python 3.10; system interpreter is Python 3.9.6
- Available interpreters: Python 3.9.6 (/usr/bin/python3), 3.14.7 (Hermes tools), 3.13.2 (pyenv), 3.11.11 (Hermes agent venv)
- Exit code rc=1; script did not produce the static-facts table (COMMAND, ARGPARSE, YAML, HERMES, 3.11-OK?, 3rd-party)

## Concepts
- Python version compatibility
- sys.stdlib_module_names
- interpreter selection

## Files
- `/tmp/qc-seven.py`

_Importance: 5 · Confidence: 1_

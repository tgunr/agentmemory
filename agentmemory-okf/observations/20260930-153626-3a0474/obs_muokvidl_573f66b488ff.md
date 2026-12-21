---
type: CommandRun
title: imgtagplus import smoke test failed with ModuleNotFoundError
description: Smoke test attempted to import imgtagplus.server from the source tree in a dedicated virtualenv
resource: agentmemory://observation/obs_muokvidl_573f66b488ff
tags: ["Python module resolution", "PYTHONPATH environment variable", "ModuleNotFoundError", "smoke test", "CLI sandbox environment", "commandrun"]
timestamp: 2026-09-30T20:48:50.886345+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 6
confidence: 1
---
# Summary

A smoke-test command tried to import imgtagplus.server from the local source tree using a dedicated virtualenv and sandbox directory. The import raised ModuleNotFoundError, indicating imgtagplus was not resolvable under the configured PYTHONPATH. The pipeline reported exit_code 0 despite the traceback, so the failure may be easy to miss unless the Python process status or unfiltered stderr is checked.

## Facts
- Command set IMGTAGPLUS_SANDBOX_DIR=/tmp/imgtagplus-smoke and PYTHONPATH=/Users/davec/Desktop/DXF/imgtagplus, then ran /tmp/imgtagplus-venv/bin/python /tmp/imgtagplus-bind-check.py with stderr piped through grep excluding Warning/warn.
- The script failed at line 10 with import imgtagplus.server as s and raised ModuleNotFoundError: No module named 'imgtagplus'.
- The observed JSON exit_code was 0, likely because the shell pipeline’s final command was grep, so the Python import failure was not reflected in the exit status.

## Concepts
- Python module resolution
- PYTHONPATH environment variable
- ModuleNotFoundError
- smoke test
- CLI sandbox environment

## Files
- `/tmp/imgtagplus-bind-check.py`
- `/Users/davec/Desktop/DXF/imgtagplus`
- `/tmp/imgtagplus-venv/bin/python`

_Importance: 6 · Confidence: 1_

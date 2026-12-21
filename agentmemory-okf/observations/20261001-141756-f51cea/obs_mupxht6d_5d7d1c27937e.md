---
type: CommandRun
title: Sanity check import fails in imgtagplus-fork venv
description: Running /tmp/hermes-sanity-check.py in project virtual environment
resource: agentmemory://observation/obs_mupxht6d_5d7d1c27937e
tags: ["Python virtual environment", "import error", "sanity check", "commandrun"]
timestamp: 2026-10-01T19:29:52.882613+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 5
confidence: 1
---
# Summary

The sanity check script failed with an import traceback when attempting to import converter from imgtagplus in the project's virtual environment. The exit code 0 is misleading because it came from the head command in the pipeline, not the Python script. The run must be re-run without piping to get the real exit code and full error output.

## Facts
- Command executed in /Users/davec/Desktop/DXF/imgtagplus-fork using .venv/bin/python
- Virtual environment prefix confirmed: /Users/davec/Desktop/DXF/imgtagplus-fork/.venv
- Script /tmp/hermes-sanity-check.py failed with Traceback at line 3: from imgtagplus import converter
- Reported exit_code 0 is from the head pipe, not the Python command; actual run failed

## Concepts
- Python virtual environment
- import error
- sanity check

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/.venv`
- `/tmp/hermes-sanity-check.py`

_Importance: 5 · Confidence: 1_

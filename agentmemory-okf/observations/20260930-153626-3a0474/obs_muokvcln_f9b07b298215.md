---
type: CommandRun
title: imgtagplus import fails with ModuleNotFoundError
description: Smoke-check script run in /tmp/imgtagplus-venv could not import imgtagplus.server
resource: agentmemory://observation/obs_muokvcln_f9b07b298215
tags: ["Python ModuleNotFoundError", "virtual environment package installation", "smoke test script", "commandrun"]
timestamp: 2026-09-30T20:48:43.399892+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 5
confidence: 1
---
# Summary

The smoke test attempted to bind-check the imgtagplus server but the Python environment could not locate the imgtagplus package. The nonzero-looking failure was hidden by the grep pipe returning exit code 0, so the underlying import problem still needs fixing or installing the package into the venv.

## Facts
- Command used IMGTAGPLUS_SANDBOX_DIR=/tmp/imgtagplus-smoke and /tmp/imgtagplus-venv/bin/python /tmp/imgtagplus-bind-check.py
- Script failed at line 10 with import imgtagplus.server as s, raising ModuleNotFoundError: No module named 'imgtagplus'
- Pipeline exited with code 0 because grep filtered the traceback, masking the actual failure

## Concepts
- Python ModuleNotFoundError
- virtual environment package installation
- smoke test script

## Files
- `/tmp/imgtagplus-bind-check.py`
- `/tmp/imgtagplus-venv/bin/python`

_Importance: 5 · Confidence: 1_

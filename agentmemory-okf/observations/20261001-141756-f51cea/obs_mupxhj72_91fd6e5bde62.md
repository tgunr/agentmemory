---
type: CommandRun
title: Sanity check failed: imgtagplus import error
description: Executed from the project directory using the project venv Python
resource: agentmemory://observation/obs_mupxhj72_91fd6e5bde62
tags: ["Python import error", "virtual environment", "ModuleNotFoundError", "sanity check script", "commandrun"]
timestamp: 2026-10-01T19:29:39.947343+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 3
confidence: 1
---
# Summary

The sanity-check script failed before it could import the converter because the selected Python environment could not find imgtagplus. This indicates either the wrong interpreter or a missing package in that environment. The next step is to verify the venv contents or installation rather than assuming a code bug.

## Facts
- Command ran from /Users/davec/Desktop/DXF/imgtagplus-fork using .venv/bin/python on /tmp/hermes-sanity-check.py
- Exit code was 1 with a traceback at line 3 of /tmp/hermes-sanity-check.py
- The failing line was from imgtagplus import converter
- Python raised ModuleNotFoundError: No module named 'imgtagplus'
- Tool hint suggested checking whether the project venv interpreter is correct or whether the package is genuinely absent, and to pip install only if missing from that venv

## Concepts
- Python import error
- virtual environment
- ModuleNotFoundError
- sanity check script

## Files
- `/tmp/hermes-sanity-check.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/.venv/bin/python`

_Importance: 3 · Confidence: 1_

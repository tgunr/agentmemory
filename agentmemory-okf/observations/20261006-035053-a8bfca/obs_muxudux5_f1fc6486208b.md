---
type: CommandRun
title: imgtagplus server import fails on undefined __file__
description: Inline Python -c execution with venv activation
resource: agentmemory://observation/obs_muxudux5_f1fc6486208b
tags: ["Python inline execution", "__file__ variable", "imgtagplus server", "security scanning", "commandrun"]
timestamp: 2026-10-07T08:24:59.079841+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 5
confidence: 1
---
# Summary

The command activated a virtual environment and ran an inline Python script to inspect imgtagplus.server. It successfully printed the default directory (/Users/davec/Desktop/DXF/Samples) but crashed with NameError when trying to access __file__, which is undefined under python -c. A security scan flagged the inline interpreter as HIGH. The exit_code of 0 comes from the shell fallback echo, so the run is treated as failed until verified with a bare re-run.

## Facts
- Default directory resolved to /Users/davec/Desktop/DXF/Samples
- NameError: __file__ is not defined when running python -c
- Static directory print failed; only default dir printed successfully
- Security scan flagged inline interpreter as HIGH risk
- Exit code 0 is from shell || fallback, not the Python command
- Command should be re-run bare to get real exit code

## Concepts
- Python inline execution
- __file__ variable
- imgtagplus server
- security scanning

## Files
- `imgtagplus/server.py`

_Importance: 5 · Confidence: 1_

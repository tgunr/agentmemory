---
type: CommandRun
title: Python venv path check fails, .venv/bin/python not found
description: Terminal command run to diagnose venv/site config; workdir was project dir but command cd'd to /tmp
resource: agentmemory://observation/obs_mwz9pnou_4b46827be352
tags: ["Python virtual environment", ".venv/bin/python", "site package tracing / pth files", "editable install", "commandrun"]
timestamp: 2026-11-27T17:41:14.670815+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to diagnose Python virtual environment and site package configuration by checking whether .venv/bin/python exists and tracing site imports for lock/deadlock/pth/editable signals. The venv Python binary was not found at the expected path, indicating the virtual environment may be missing or located elsewhere. The command was auto-approved despite being flagged for script execution via the -c flag.

## Facts
- Tool: terminal; task_id: 20261005_021022_78c10e; tool_call_id: call-d7d815fa-1532-4965-bffb-8ddce46de7f5
- Command attempted `.venv/bin/python -c "print('from /tmp')"` from /tmp; failed with "No such file or directory"
- Second part ran `.venv/bin/python -v -c "pass"` grepping for lock|deadlock|pth|editable; no matches shown
- workdir parameter was /Users/davec/Desktop/DXF/imgtagplus, but actual cwd was /private/tmp due to `cd /tmp` in command
- Exit code 0, is_error false, error_message null; command auto-approved under saved "always" approval for -c script execution

## Concepts
- Python virtual environment
- .venv/bin/python
- site package tracing / pth files
- editable install

## Files
- `/Users/davec/Desktop/DXF/imgtagplus`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Venv python test fails with resource deadlock
description: Terminal command in /Users/davec/Desktop/DXF/imgtagplus removed lock files and tested .venv/bin/python
resource: agentmemory://observation/obs_mwz9pb4v_9813d6168cc7
tags: ["Python virtual environment", "venv", "resource deadlock", "OSError", "site-packages", "commandrun"]
timestamp: 2026-11-27T17:40:58.399218+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to clean virtual environment lock files and verify the Python venv at the project path. The venv python invocation failed with a resource deadlock OSError while loading site packages, though the shell exit code remained 0. The command had been pre-approved by the user for script execution via -c flags.

## Facts
- Command removed .venv/.lock and .venv/lib/python3.14/site-packages/setuptools/_vendor/.lock, then ran .venv/bin/python -c to verify the venv
- Working directory: /Users/davec/Desktop/DXF/imgtagplus
- Python venv test failed with OSError: [Errno 11] Resource deadlock avoided at frozen site line 624 in venv
- Shell exit code was 0 despite the Python error output
- Command duration: 320ms; auto-approved via saved 'always' approval for script execution via -c flag

## Concepts
- Python virtual environment
- venv
- resource deadlock
- OSError
- site-packages

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/bin/python`
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/lib/python3.14/site-packages/setuptools/_vendor/.lock`

_Importance: 4 · Confidence: 1_

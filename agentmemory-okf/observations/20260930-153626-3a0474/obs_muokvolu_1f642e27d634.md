---
type: CommandRun
title: imgtagplus bind-check script failed to import module
description: Verification of 0.0.0.0 wildcard bind on port 5099
resource: agentmemory://observation/obs_muokvolu_1f642e27d634
tags: ["Python module import path resolution", "server socket binding 0.0.0.0 wildcard", "venv interpreter execution", "commandrun"]
timestamp: 2026-09-30T20:48:58.959759+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 4
confidence: 1
---
# Summary

A Python smoke-test script intended to verify that the imgtagplus server binds to 0.0.0.0 by default on a free port failed immediately with ModuleNotFoundError, preventing the lsof bind verification from running. The sys.path manipulation in the script did not make the imgtagplus package importable from the venv interpreter.

## Facts
- Script /tmp/imgtagplus-bind-check.py attempted to import imgtagplus.server
- ModuleNotFoundError: No module named 'imgtagplus' raised at line 11
- sys.path entries added: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/.. and /Users/davec/Desktop/DXF/imgtagplus
- Command executed from /Users/davec/Desktop/DXF/imgtagplus with IMGTAGPLUS_SANDBOX_DIR=/tmp/imgtagplus-smoke
- Interpreter: /tmp/imgtagplus-venv/bin/python
- Target port for bind check: 5099
- Shell pipeline exit code was 0 (grep exit code masked python failure)

## Concepts
- Python module import path resolution
- server socket binding 0.0.0.0 wildcard
- venv interpreter execution

## Files
- `/tmp/imgtagplus-bind-check.py`
- `/Users/davec/Desktop/DXF/imgtagplus`

_Importance: 4 · Confidence: 1_
